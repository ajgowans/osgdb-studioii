# Obscure Systems Games DB for MiSTer - RCA Studio II / MPT-02 / Visicom

Collection of RCA Studio II / MPT-02 / Visicom software for the [MiSTer core](https://github.com/MiSTer-devel/StudioII_MiSTer). Source: RCA-Studio-II-1G1R_v37.3.zip.

Contains the source collection’s native ST2 cartridges and original CHIP-8 programs. Select the matching Studio II, Studio III or Visicom machine; CHIP-8 uses the bundled OpenStudio2 interpreter. Visicom titles require Visicom mode. BIOS and interpreter files are managed by BIOS DB. All native ST2 containers have valid RCA2 headers and block counts. Individual titles still need hardware testing.

### How to install

Add the following entry to `downloader.ini` on the root of your MiSTer SD card and run MiSTer Downloader or Update All.

```ini
[ajgowans/osgdb-studioii]
db_url = https://raw.githubusercontent.com/ajgowans/osgdb-studioii/db/db.json.zip
```
