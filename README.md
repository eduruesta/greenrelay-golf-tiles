# GreenRelay golf tiles

Greens and hole lines of golf courses, cut into 1° × 1° tiles for the GreenRelay app.

- `manifest.json`: version, build date and the size in bytes of every tile.
- `tiles/<lat>_<lon>.json`: the tile whose south-west corner is `<lat>°, <lon>°`.
  - `greens`: `{ id, ring }`, the OpenStreetMap way id and the polygon as `[lat, lon]` pairs.
  - `holes`: `{ id, line, ref?, par? }`, the tee and the green end of each `golf=hole` way, with its hole number and par when mapped.

## License and attribution

This is a derived database of OpenStreetMap data, published under the
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

**© OpenStreetMap contributors.** See <https://www.openstreetmap.org/copyright>.

Anyone may copy, adapt and use these tiles as long as they keep this attribution and share any
adapted version under the same license.

## How the tiles are built

Extracts come from [Geofabrik](https://download.geofabrik.de/) and are processed with
`scripts/build-world-tiles.py` from the [GreenRelay](https://github.com/eduruesta/greenrelay) project.
Courses missing from OpenStreetMap are missing here. You can add them at <https://www.openstreetmap.org/>;
they appear in the next build.
