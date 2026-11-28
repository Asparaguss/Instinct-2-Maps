# Instinct 2 Maps

[Download OpenMaps I2 Pack Builder for Windows](https://github.com/Asparaguss/Instinct-2-Maps/releases/latest/download/OpenMaps-I2-Pack-Builder.exe)

The builder runs on Windows x64 as a single EXE with the runtime included. It creates offline maps for the OpenMaps Instinct 2 beta.

1. Open a local `.osm.pbf` or `.osm` extract and click the centre of the area. Start with 2 × 2 km, or choose a smaller square if the area is too dense.
2. Select **Export pack ZIP**. Upload the ZIP to a [Cloudflare Pages Direct Upload project](https://developers.cloudflare.com/pages/get-started/direct-upload/#drag-and-drop).
3. Paste the public Pages address into the builder and select **Check and copy manifest URL**.
4. In Connect IQ, paste the URL into **Offline vector pack URL (HTTPS)** and save the setting. After it syncs, choose **Get maps** in the OpenMaps beta on the watch to start downloading. Once saved, the map works offline.

[Get an OSM extract from Geofabrik](https://download.geofabrik.de/) · [OpenStreetMap data attribution](https://www.openstreetmap.org/copyright) · [Bundled .NET notices](DOTNET-NOTICES.txt)
