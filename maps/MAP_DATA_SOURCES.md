# Map data sources

- `china-provinces.geojson`: province boundaries from [Supeset/China-GeoData](https://github.com/Supeset/China-GeoData), `geojson/china_province_full.geojson`.
- `jiangsu-cities.geojson`: the 13 complete city features with `parent.adcode = 320000`, extracted from the same repository's `geojson/china_province_city_full.geojson` on 2026-10-09. Feature codes, geometry and properties are preserved.
- Both files use the repository's MIT license, included in `CHINA_GEOJSON_LICENSE.txt`.

Boundaries are bundled locally, without runtime requests to a third-party map API. The national map retains province boundaries; only Jiangsu supports city drill-down. Hong Kong and Macau use labeled leader lines for readable, accessible selection at the national scale; these labels do not change their geometry.
