# Release notes

Newest version first. Each release fits exactly the VIOFO firmware versions listed in its section;
download them from <https://www.viofo.com/pages/firmware>.

## v1.3 – 2026-12-03

> **Warning:** flashing modified firmware always carries a risk of making the camera unusable
> ("bricking") and may void your warranty and claims against VIOFO.

### Preparations for a companion app

A329/A229 family and VS1: the camera answers a few new WiFi commands that an upcoming companion app
will use. Without such an app nothing changes, and the VIOFO app works as before.

- `cmd=9900` reports the installed NECKTIED version and its own commands.
- `cmd=9901` reports the status: Sun mode, today's sunrise and sunset, the active HDR window, and
  whether time zone and daylight saving time follow GPS and the rule. Read only; the camera keeps recording.
- `cmd=9902&par=1|0` switches Sun HDR on or off (like choosing "Sun" or "Auto" in the menu).

### Changed

- A329/A229 family and VS1: Sun HDR stays on after flashing a new NECKTIED version. The camera keeps
  its settings, and NECKTIED reads the Sun mode back from them.
- VS1: flashing NECKTIED over the same base firmware keeps all camera settings (the original resets
  them after every update). Coming from a different firmware version, the camera resets as before.
- Without GPS time sync, the clock no longer jumps by one hour after the first start or a new flash.

### Supported firmware

<!-- firmware-table -->
| Camera | Firmware | Tested on a device |
|---|---|---|
| A329S | V2.2_260815 | yes |
| A329T | V2.2_260815 | no (lab-tested) |
| A329TC | V2.2_260815 | no (lab-tested) |
| A329WW | V2.2_260815 | no (lab-tested) |
| A329 | V2.0_260812 | no (lab-tested) |
| A229 Plus | V1.5_260813 | no (lab-tested) |
| A229 Pro | V1.5_260813 | no (lab-tested) |
| A229 Pro Tele | V1.5_260813 | no (lab-tested) |
| A229 Ultra | V1.2_260813 | no (lab-tested) |
| VS1 | V1.1_260812 | no (lab-tested) |
| A119 Mini | V1.2 (2026-08-26) | no (lab-tested) |
| A119 Mini 2 | V3.2 (2026-08-26) | no (lab-tested) |
| A119 V3 | V2.6 (2024-10-31) | no (lab-tested) |
<!-- /firmware-table -->

### Known limitations

- Most cameras are lab-tested only; see [TESTED.md](TESTED.md) and please report your results
- New WiFi commands: lab-tested only, not yet tried on a camera; the companion app is not released yet
- A119 Mini / Mini 2 and A119 V3: no new WiFi commands
- No daylight saving time for zones with other rules (e.g. Israel, Egypt, Lebanon, Cuba, Lord Howe Island)
- A119 Mini / Mini 2: no own power-off image (the camera shows none); VS1: no display
- A119 V3: no time zone detection; daylight saving time follows the set offset (Europe, USA/Canada only);
  whether the camera starts the test files is not yet confirmed
- A129 Plus Duo, A129 Pro Duo, A139 Pro, A139 2CH/3CH, T130, WM1: planned, not yet in the patcher

## v1.2 – 2026-11-25

> **Warning:** flashing modified firmware always carries a risk of making the camera unusable
> ("bricking") and may void your warranty and claims against VIOFO.

### New

- A119 V3: test without flashing (experimental, not yet confirmed on any device). The patcher also builds
  test files from your original firmware (`FWA119VT.BIN`, `FW96670T.BIN`); the camera may start them
  from the memory card without installing anything. Do not put `FWA119V3.bin` on the card at the same
  time – that file would install the update. In the browser choose "Try it first"; the command line
  writes the files to the folder `NECKTIED_SD_TEST`. Please report whether it works on your camera.

### Supported firmware

<!-- firmware-table -->
| Camera | Firmware | Tested on a device |
|---|---|---|
| A329S | V2.2_260815 | yes |
| A329T | V2.2_260815 | no (lab-tested) |
| A329TC | V2.2_260815 | no (lab-tested) |
| A329WW | V2.2_260815 | no (lab-tested) |
| A329 | V2.0_260812 | no (lab-tested) |
| A229 Plus | V1.5_260813 | no (lab-tested) |
| A229 Pro | V1.5_260813 | no (lab-tested) |
| A229 Pro Tele | V1.5_260813 | no (lab-tested) |
| A229 Ultra | V1.2_260813 | no (lab-tested) |
| VS1 | V1.1_260812 | no (lab-tested) |
| A119 Mini | V1.2 (2026-08-26) | no (lab-tested) |
| A119 Mini 2 | V3.2 (2026-08-26) | no (lab-tested) |
| A119 V3 | V2.6 (2024-10-31) | no (lab-tested) |
<!-- /firmware-table -->

### Known limitations

- Most cameras are lab-tested only; see [TESTED.md](TESTED.md) and please report your results
- No daylight saving time for zones with other rules (e.g. Israel, Egypt, Lebanon, Cuba, Lord Howe Island)
- A119 Mini / Mini 2: no own power-off image (the camera shows none); VS1: no display
- A119 V3: no time zone detection; daylight saving time follows the set offset (Europe, USA/Canada only);
  whether the camera starts the test files is not yet confirmed
- A129 Plus Duo, A129 Pro Duo, A139 Pro, A139 2CH/3CH, T130, WM1: planned, not yet in the patcher

## v1.1 – 2026-11-23

> **Warning:** flashing modified firmware always carries a risk of making the camera unusable
> ("bricking") and may void your warranty and claims against VIOFO.

### New

- A119 V3 in the patcher (experimental: emulation and boot-loader checks only, not yet tested on a
  device). Version tag `-NECKTIED`, daylight saving time by rule, Sun HDR via the HDR timer
  (off **00:MM**, on **12:NN**), own power-on/power-off images. No time zone detection and no SD mode.
  After the update check the version; if the firmware file is still on the card, delete it.

### Changed

- A329/A229 family: the time zone from the GPS position needs only "GPS time sync" on; it no longer
  depends on the "Daylight saving time" setting. With daylight saving time off, the camera follows
  the zone and keeps standard time all year.

### Supported firmware

<!-- firmware-table -->
| Camera | Firmware | Tested on a device |
|---|---|---|
| A329S | V2.2_260815 | yes |
| A329T | V2.2_260815 | no (lab-tested) |
| A329TC | V2.2_260815 | no (lab-tested) |
| A329WW | V2.2_260815 | no (lab-tested) |
| A329 | V2.0_260812 | no (lab-tested) |
| A229 Plus | V1.5_260813 | no (lab-tested) |
| A229 Pro | V1.5_260813 | no (lab-tested) |
| A229 Pro Tele | V1.5_260813 | no (lab-tested) |
| A229 Ultra | V1.2_260813 | no (lab-tested) |
| VS1 | V1.1_260812 | no (lab-tested) |
| A119 Mini | V1.2 (2026-08-26) | no (lab-tested) |
| A119 Mini 2 | V3.2 (2026-08-26) | no (lab-tested) |
| A119 V3 | V2.6 (2024-10-31) | no (lab-tested) |
<!-- /firmware-table -->

### Known limitations

- Most cameras are lab-tested only; see [TESTED.md](TESTED.md) and please report your results
- No daylight saving time for zones with other rules (e.g. Israel, Egypt, Lebanon, Cuba, Lord Howe Island)
- A119 Mini / Mini 2: no own power-off image (the camera shows none); VS1: no display
- A119 V3: no time zone detection; daylight saving time follows the set offset (Europe, USA/Canada only)
- A129 Plus Duo, A129 Pro Duo, A139 Pro, A139 2CH/3CH, T130, WM1: planned, not yet in the patcher

## v1.0 – 2026-11-22

First public release.

> **Warning:** flashing modified firmware always carries a risk of making the camera unusable
> ("bricking") and may void your warranty and claims against VIOFO. Try the SD mode first – it does
> not change the firmware.

### New

- Automatic time zone from the GPS position
- Daylight saving time by the real rule of the zone: Europe, USA/Canada, Australia, New Zealand, Chile
- "Sun" option in the HDR menu: HDR switches on before sunset and off after sunrise
- Version tag `-NECKTIED` and own power-on/power-off images, so you see at start-up that NECKTIED is running
- Patcher for the browser and the command line: you download the original firmware from VIOFO, the
  patcher builds the NECKTIED firmware on your own computer –
  **<https://necktiedhummingbird.github.io/Viofo-Necktied/>**
- SD mode packages for the A329 family, A229 family and VS1: try NECKTIED without flashing

### Supported firmware

<!-- firmware-table -->
| Camera | Firmware | Tested on a device |
|---|---|---|
| A329S | V2.2_260815 | yes |
| A329T | V2.2_260815 | no (lab-tested) |
| A329TC | V2.2_260815 | no (lab-tested) |
| A329WW | V2.2_260815 | no (lab-tested) |
| A329 | V2.0_260812 | no (lab-tested) |
| A229 Plus | V1.5_260813 | no (lab-tested) |
| A229 Pro | V1.5_260813 | no (lab-tested) |
| A229 Pro Tele | V1.5_260813 | no (lab-tested) |
| A229 Ultra | V1.2_260813 | no (lab-tested) |
| VS1 | V1.1_260812 | no (lab-tested) |
| A119 Mini | V1.2 (2026-08-26) | no (lab-tested) |
| A119 Mini 2 | V3.2 (2026-08-26) | no (lab-tested) |
<!-- /firmware-table -->

### Known limitations

- Most cameras are lab-tested only; see [TESTED.md](TESTED.md) and please report your results
- No daylight saving time for zones with other rules (e.g. Israel, Egypt, Lebanon, Cuba, Lord Howe Island)
- A119 Mini / Mini 2: no own power-off image (the camera shows none); VS1: no display
- A119 V3, A129 Plus Duo, A129 Pro Duo, A139 Pro, A139 2CH/3CH, T130, WM1: planned, not yet in the patcher
