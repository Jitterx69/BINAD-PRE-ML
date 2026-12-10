# BINAD-PRE geospatial workbench

This initial desktop application supports offline source intake and review. Start it from this folder with `py -3 binad.py` on Windows or `python3 binad.py` on Linux. It requires Python 3.9+ with Tk, a graphical desktop and SQLite. On Debian-family Linux distributions Tk is available as `python3-tk`.

Use **Import GeoJSON** to load a WGS84 FeatureCollection up to 4 MB. Select a source layer to inspect its full extent, import time, feature count, checksum and review notes. The view shows longitude and latitude on linear axes. Distance, area, polygon validity, antimeridian handling and altitude semantics require further GIS work. Review notes are stored with the selected source. Reimporting the same bytes reuses the existing entry.

The catalog stores the original bytes in SQLite under the user's local application data directory. **Back up catalog** creates a consistent SQLite snapshot at a new path. To restore, close the application and copy the snapshot into the BINAD-PRE application data directory as catalog.sqlite3 after preserving any existing database.

## Engineering review

| Manuscript | Implication for implementation | Current coverage |
| --- | --- | --- |
| BINAD-44 architecture | PRE works on pre-mission evidence. VISTA and Volk own separate onboard responsibilities. | Offline source inspection only. |
| PRE software development master | Sixteen screens span intake through assurance, signing and debrief. Provenance must survive export and revision. | Partial coverage of the workspace and source QA screens. Original bytes, content identity, review history and database snapshots are implemented. |
| PRE ML/DL development master | The 19 proposed model services require representative data, calibration and independent evaluation. | No model weights or validation corpus were supplied. The viewer uses deterministic geometry parsing. |

Further desktop engineering includes project isolation, worker-process ingestion, raster and GeoPackage support, CRS transformations, georeferencing uncertainty, calibration records, signed evidence archives and debrief tooling. Windows and Linux installer builds, native UI testing and scale benchmarks are outstanding.

The GeoJSON parser supports a restricted coordinate and geometry subset of [RFC 7946](https://www.rfc-editor.org/rfc/rfc7946). Catalog snapshots use SQLite's [online backup mechanism](https://www.sqlite.org/backup.html).
