# ark_pi_image

Builds Raspberry Pi OS images for ARK's Compute Module carriers, with the carrier's `config.txt` and [ARK-OS](https://github.com/ARK-Electronics/ARK-OS) baked in. Released images are on [downloads.arkelectron.com/pi](https://downloads.arkelectron.com/pi/).

| Carrier | Designed for | Also works, with limitations | Hostname |
|---|---|---|---|
| [ARK Pi6X Flow](https://docs.arkelectron.com/products/flight-controller/ark-pi6x-flow) | `pi6x-cm4` | `pi6x-cm5` | `pi6x.local` |
| [ARK Just A Pi](https://docs.arkelectron.com/products/embedded-computers/ark-just-a-pi) | `justapi-cm5` | `justapi-cm4` | `just-a-pi.local` |

## Build and flash

Needs a Linux host with `sudo` and ~10 GB free.

```bash
./build.sh --target pi6x-cm4 --provision   # staging/pi6x-cm4-trixie-ark-os.img
./flash.sh --target pi6x-cm4               # finds the SD card, asks y/N
```

- Without `--target`, both prompt with a list of targets.
- The first build downloads the base image (~550 MB); later builds take about 5 minutes.
- `flash.sh` refuses partitions and any disk behind the host's system mounts or swap. To pick the device yourself: `./flash.sh --target pi6x-cm4 /dev/sdX`.
- Without `--provision`, the image has the carrier config but no ARK-OS.
- Logs go to `staging/{setup,build,flash}.log.txt`.

Boot the carrier and log in with `ssh pi@<hostname>`, password `raspberry`.

## eMMC

A compute module with eMMC is flashed over USB. Put the carrier in boot mode, run [`rpiboot`](https://www.raspberrypi.com/documentation/computers/compute-module.html#flashing-the-compute-module-emmc) to expose the eMMC as a drive, then `./flash.sh --target <target> /dev/sdX`.

- **Pi6X:** short the `BOOT` header next to the micro USB and connect the micro USB. Remove the jumper afterwards.
- **Just A Pi:** hold `BOOT` while powering on and connect the USB JST-GH port.

## What's in the image

Raspberry Pi OS Lite (64-bit, Trixie) and ARK-OS, at the versions pinned in `versions.env`. `/etc/ark-os-image.json` records what built the image.

The default camera is the Raspberry Pi Camera Module 3 (IMX708). For another camera, change the `dtoverlay=imx708` lines in `/boot/firmware/config.txt` (`imx219` = Camera Module 2, `imx477` = HQ).

### Carrier notes

- **Just A Pi, CAM2:** the carrier ties that connector's camera power enable high, so a Camera Module 3 there misses its power-on reset. `ark-imx708-reset.service` resets it over I2C at boot.
- **Just A Pi, UART4 connector pin 4:** GPIO18 is a GNSS PPS input, `/dev/pps0`. For PWM2 there, replace `dtoverlay=pps-gpio,gpiopin=18,pull=down` in `config.txt` with `dtoverlay=pwm,pin=18,func=2`.
- **Pi6X with a CM5:** `dds-agent` defaults to `/dev/ttyAMA4`; set it to `/dev/ttyAMA3` on ARK-OS's Services page.
- **Pi6X with a CM5, bootloader:** with a CM5 bootloader older than 2025-11-27 the carrier's USB hub never enumerates, and Raspberry Pi OS doesn't update the bootloader. `ark-cm5-bootloader-update.service` installs the image's default bootloader at boot, keeping the module's bootloader config, and reboots once.

### ARK Hadron Adapter on the Just A Pi

The `justapi-cm5` image carries the driver (`ov64b40`, built with DKMS) and overlay for the FLIR Hadron 640R's visible camera.

- **Cabling:** the CSI ribbon goes to CAM1 (J2) and the USB to the USB 2.0 JST-GH. J3 goes to the UART2 connector with a straight 6-pin JST-GH cable, which puts the adapter's SCL and SDA on GPIO6 and GPIO7.
- **`config.txt`:** in `/boot/firmware/config.txt`, change `dtoverlay=imx708,cam0` to `dtoverlay=ov64b40,cam0`, change `dtoverlay=uart2,ctsrts` to `dtoverlay=uart2`, and uncomment `dtoverlay=i2c-gpio,i2c_gpio_sda=7,i2c_gpio_scl=6,bus=7`. UART2 keeps TX and RX.
- **CAM2 (J1):** the Hadron works there too. Keep `dtoverlay=imx708,cam0` and change `dtoverlay=imx708` to `dtoverlay=ov64b40`. The carrier ties CAM2's pin 17 high, so the Hadron's reset is always released. CAM2 has no pin 18, so the Pi can't read the sync pulses there; the IMU still tags them.
- **Visible camera:** 2304x1728 RAW10 (RGGB) at 20 fps on two lanes at 799.2 Mbps. The Pi 5's CSI-2 receiver takes at most 1.5 Gbps per lane, which rules out the Jetson driver's modes; this one comes from the Ingenic T40 SDK's table. libcamera doesn't support the sensor (no camera helper or tuning file), so `rpicam-*` and ARK-OS's RTSP server don't see it. Capture raw frames with V4L2; device numbers depend on probe order, so look them up by name:

  ```bash
  for m in /dev/media*; do media-ctl -d $m -p | grep -q ': ov64b40 ' && MEDIA=$m; done
  SENSOR=$(media-ctl -d $MEDIA -e "$(media-ctl -d $MEDIA -p | sed -n 's/^- entity [0-9]*: \(ov64b40 [^ ]*\) .*/\1/p')")
  VIDEO=$(media-ctl -d $MEDIA -e rp1-cfe-csi2_ch0)
  F='fmt:SRGGB10_1X10/2304x1728 field:none colorspace:raw xfer:none ycbcr:601 quantization:full-range'
  media-ctl -d $MEDIA -l '"csi2":4 -> "rp1-cfe-csi2_ch0":0 [1]'
  media-ctl -d $MEDIA -V "\"csi2\":0 [$F], \"csi2\":4 [$F]"
  v4l2-ctl -d $VIDEO --set-fmt-video=width=2304,height=1728,pixelformat=pRAA
  v4l2-ctl -d $VIDEO --stream-mmap --stream-count=20 --stream-to=frames.raw
  ```

  Exposure (lines), analogue gain (0x100 = 1x), vertical blanking (998 for 20 fps, down to 128 for 29.4 fps) and a colour-bar test pattern are controls on the sensor's subdevice: `v4l2-ctl -d $SENSOR -l`. To reload the driver, reboot: unloading and reloading a sensor module oopses the Pi kernel's CSI-2 receiver driver (`rp1-cfe`).
- **Thermal camera:** the Boson is a UVC camera ("FLIR Video") at 30 fps.
- **IMU:** the adapter's ICM-45686 is at `0x68` on `/dev/i2c-7`; the Hadron's own IMU answers at `0x28`.
- **Reset:** CAM1 pin 17 is the Hadron's reset, which its Boson shares. The overlay holds it released for good, so no camera driver powering down resets the Boson.
- **Frame sync:** the Hadron's sync line goes to CAM1 pin 18 (GPIO35) and to the IMU's FSYNC pin. The Pi only reads GPIO35; apart from the CM5 holding it low during boot, nothing on the Pi drives it. As sync master, the Boson sends a 1.8 V pulse 50 to 100 ns wide, with rounded edges, for each of its 60 Hz core frames; a scope needs a fast single-shot trigger to show it.
- **The CM5's pull-up:** the CM5 pulls GPIO35 up to 3.3 V through 15 kΩ on the module, and no setting removes it. The Boson holds the sync line low at power-on and pulses it as sync master, so in normal use the pull-up only loads its output: on a scope, the pulses on CAM1 look the same as on CAM2, which has no pull-up. The line rises above the Hadron's 2.1 V input limit only when nothing drives it: for a moment during boot, with the Boson as a sync slave, or with the Hadron unpowered while the CM5 is on. The 1.8 V inputs on the line then clamp it at about 2.2 V, so about 75 µA flows into them. A divider or a larger series resistor on the adapter would also flatten the Boson's narrow pulses, so staying in spec would need a one-way buffer on the adapter, which would also stop a host from driving the line.

### ARK Boson Adapter on the Just A Pi

The `justapi-cm5` image carries the driver (`boson`, built with DKMS) and overlay for a FLIR Boson+ with the MIPI interface.

- **Cabling:** the CSI ribbon goes to CAM1 (J2) or CAM2 (J1). J3 goes to the UART2 connector. Rev 1.0 adapters swap the Boson's UART TX and RX, so the cable crosses pins 2 and 3; pins 4 and 5 run straight, which puts the adapter's SCL and SDA on GPIO6 and GPIO7.
- **`config.txt`:** in `/boot/firmware/config.txt`, change `dtoverlay=imx708,cam0` to `dtoverlay=boson,cam0` for CAM1, or `dtoverlay=imx708` to `dtoverlay=boson` for CAM2. Then change `dtoverlay=uart2,ctsrts` to `dtoverlay=uart2` and uncomment `dtoverlay=i2c-gpio,i2c_gpio_sda=7,i2c_gpio_scl=6,bus=7`.
- **Video:** 640x512 at 60 fps on two lanes at 492 Mbps, either colourised by the Boson (UYVY) or as pre-AGC 14-bit data. The driver controls the Boson over the CSI connector's I2C, so the video doesn't need J3. libcamera doesn't support the camera, so `rpicam-*` and ARK-OS's RTSP server don't see it. Set up the media graph and capture with V4L2:

  ```bash
  for m in /dev/media*; do media-ctl -d $m -p | grep -q ': boson ' && MEDIA=$m; done
  SENSOR=$(media-ctl -d $MEDIA -p | sed -n 's/^- entity [0-9]*: \(boson [^ ]*\) .*/\1/p')
  VIDEO=$(media-ctl -d $MEDIA -e rp1-cfe-csi2_ch0)
  F='fmt:UYVY8_1X16/640x512 field:none colorspace:srgb'
  media-ctl -d $MEDIA -l '"csi2":4 -> "rp1-cfe-csi2_ch0":0 [1]'
  media-ctl -d $MEDIA -V "\"$SENSOR\":0 [$F], \"csi2\":0 [$F], \"csi2\":4 [$F]"
  v4l2-ctl -d $VIDEO --set-fmt-video=width=640,height=512,pixelformat=UYVY
  v4l2-ctl -d $VIDEO --stream-mmap --stream-count=60 --stream-to=frames.uyvy
  ```

  To stream it as RTP H.264 to port 5600, which QGroundControl's UDP h.264 video source plays, run this after the setup above, with your ground station's address. The Pi 5 has no H.264 encoder, so x264 encodes on the CPU; this takes about a third of one core. Keep the `I420` and `framerate` caps: without them, x264 gets 4:4:4 video, which most decoders can't play, and assumes 120 fps.

  ```bash
  gst-launch-1.0 v4l2src device=$VIDEO ! video/x-raw,format=UYVY,width=640,height=512,framerate=60/1 \
    ! videoconvert ! video/x-raw,format=I420 \
    ! x264enc tune=zerolatency speed-preset=ultrafast bitrate=4000 key-int-max=60 \
    ! rtph264pay config-interval=1 pt=96 ! udpsink host=<ground station> port=5600 sync=false
  ```

- **14-bit:** use `F='fmt:Y14_1X14/640x512 field:none colorspace:raw xfer:none ycbcr:601 quantization:full-range'` and `pixelformat=Y14P`. The Pi 5's CSI-2 receiver doesn't unpack RAW14, even though its driver offers to, so unpack it in software. Every 7 bytes hold 4 pixels: first each pixel's top 8 bits, then a 24-bit little-endian word with each pixel's low 6 bits, the first pixel's in bits 0 to 5. The Boson+ refuses 16-bit output over MIPI.
- **Boson settings:** the driver changes only the video output, and saves nothing to the Boson's flash. Palette, flat-field correction and frame sync go over the Boson's UART, `/dev/ttyAMA2` at 921600 8N1, with FLIR's protocol. The factory palette is white hot, which looks grey.
- **IMU:** the adapter's ICM-45686 is at `0x68` on `/dev/i2c-7`.
- **Frame sync:** the Boson's `EXT_SYNC` goes to the CSI connector's pin 18 and to the IMU's FSYNC pin. With the Boson as sync master (FLIR function `0x00050098`, 1), it pulses once per 60 Hz frame. On CAM1, pin 18 is GPIO35, which the Pi only reads. CAM2 has no pin 18, so there only the IMU sees the pulses. With sync off the Boson holds the line low; the CM5's 15 kΩ pull-up raises it above the Boson's 1.8 V only when nothing drives it, as with the Hadron above.
- **Reload and errors:** reboot to reload the driver, as with the Hadron. `rp1-cfe` also oopses when a sensor fails to start streaming, so if the Boson rejects the stream setup, the driver logs `stream start failed` to the kernel log and the capture waits without frames.

## Targets

A target is a carrier × compute module, `targets/<name>.target`:

| Key | |
|---|---|
| `TARGET_HOSTNAME` | Required |
| `TARGET_DESC` | Shown in the target picker |
| `CONFIG_TXT_DISABLE` | Stock `config.txt` lines to comment out |
| `CONFIG_TXT_APPEND` | Block appended after `[all]` |
| `TARGET_MODULES` | Kernel modules to load at boot |
| `TARGET_UNITS` | systemd units from `targets/units/` to install and enable |
| `TARGET_BIN` | Scripts from `targets/bin/` to install in `/usr/local/sbin` |
| `TARGET_DRIVERS` | Drivers from `drivers/` to build with DKMS, with their overlays |

## Releases

Each carrier has its own tag: `pi6x-v<major>.<minor>.<patch>` or `just-a-pi-v<major>.<minor>.<patch>`.

1. Push the tag. **Release** builds every `targets/<carrier>-*.target` (`just-a-pi` builds `justapi-*`) and publishes the images as an unlisted draft at `downloads.arkelectron.com/dev/pi/<carrier>/<version>/`. A draft expires 90 days after upload.
2. Bench-test the draft. In `ark-bench --debug`, write a card with the carrier's Fixture SD Card product and **Write latest DRAFT image** ticked, then pass the carrier's production test on it. A release too simple to need the bench skips this step.
3. Promote it: `gh workflow run promote.yml -f tag=<tag>`. **Promote** copies the draft byte for byte to `pi/<carrier>/<version>/` and makes that version `latest/`.

Release can also run by hand on a branch to build test images. Those stay run artifacts and are never published.
