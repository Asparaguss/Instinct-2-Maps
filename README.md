# Instinct 2 Maps

## Download the map builder

- [Windows (64-bit EXE)](https://github.com/Asparaguss/Instinct-2-Maps/releases/latest/download/OpenMaps-I2-Pack-Builder.exe)
- [Linux (64-bit AppImage)](https://github.com/Asparaguss/Instinct-2-Maps/releases/latest/download/OpenMaps-I2-Pack-Builder-linux-x64.AppImage)
- [Download Instinct 2 Maps from Connect IQ](https://apps.garmin.com/apps/2f516561-50bb-4fd1-bad5-9575b6c14e18)

The builder creates offline vector maps for Instinct 2 Maps. Both desktop builds include the .NET runtime and share the same map creation functionality.

### Run on Linux

Download the AppImage for Intel/AMD 64-bit Linux, make it executable, and run it:

```sh
chmod +x OpenMaps-I2-Pack-Builder-linux-x64.AppImage
./OpenMaps-I2-Pack-Builder-linux-x64.AppImage
```

No Wine or separate .NET installation is required. A Linux graphical desktop is required. If FUSE is unavailable, including in WSLg, use:

```sh
./OpenMaps-I2-Pack-Builder-linux-x64.AppImage --appimage-extract-and-run
```

The Linux build was tested on Ubuntu 24.04 with WSL2/WSLg.

## Create and install a map

1. Choose **Download from Geofabrik** and select a country or smaller region, or open a local `.osm.pbf` or `.osm` extract. The builder opens the file after the download finishes. Click the map centre and start with a 2 × 2 km square.
2. Select **Export pack ZIP**. Upload the ZIP to a [Cloudflare Pages Direct Upload project](https://developers.cloudflare.com/pages/get-started/direct-upload/#drag-and-drop).
3. Paste the public Pages address into the builder and select **Check and copy manifest URL**.
4. In Connect IQ, paste the URL into **Offline vector pack URL (HTTPS)** and save the setting. After it syncs, choose **Get maps** in Instinct 2 Maps on the watch to start downloading. Once saved, the map works offline.

[Get an OSM extract from Geofabrik](https://download.geofabrik.de/) · [OpenStreetMap data attribution](https://www.openstreetmap.org/copyright) · [Third-party notices](https://github.com/Asparaguss/Instinct-2-Maps/releases/latest/download/THIRD-PARTY-NOTICES.txt) · [SHA-256 checksums](https://github.com/Asparaguss/Instinct-2-Maps/releases/latest/download/SHA256SUMS.txt)
