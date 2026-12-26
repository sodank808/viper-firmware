# Viper firmware

Firmware releases for Viper handhelds, downloaded by the devices' Software Update screen.

- Release files: the update images, littlefs files and full-flash images for each release, under [Releases](../../releases).
- Manifest: `https://sodank808.github.io/viper-firmware/v1/stable.json`, on the `gh-pages` branch. It's signed; a device installs only a release the manifest lists, with the SHA-256 it gives.

Don't edit `gh-pages` by hand: releases are published from the firmware's repo with `release_firmware.py publish`.
