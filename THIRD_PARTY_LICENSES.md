# Third-party software

PROBIX uses these libraries unchanged. Versions are those of the 0.1.0 Windows build; licences are as declared by each package.

| Library | Version | Licence | Used for |
|---|---|---|---|
| Python | 3.12 | PSF | runtime |
| Lark | 1.3.1 | MIT | parser |
| NumPy | 2.5.5 | BSD-3-Clause and others | numbers |
| pandas | 3.1.2 | BSD-3-Clause | tables |
| GeoPandas | 1.2.1 | BSD-3-Clause | spatial tables |
| Shapely (GEOS) | 2.2.0 | BSD-3-Clause (GEOS: LGPL-2.1) | geometry |
| pyproj (PROJ) | 3.8.0 | MIT (PROJ: MIT) | coordinate systems |
| pyogrio (GDAL) | 0.13.0 | MIT (GDAL: MIT) | file formats |
| NetworkX | 3.7 | BSD-3-Clause | networks |
| Matplotlib | 3.11.2 | Matplotlib licence (PSF-based) | maps, charts |
| Pillow | 13.0.0 | MIT-CMU | images |
| ezdxf | 1.4.5 | MIT | DXF |
| trimesh | 5.2.6 | MIT | meshes |
| mapbox_earcut | 2.1.0 | ISC | triangulation |
| PyVista, pyvistaqt | 0.49.3, 0.14.2 | MIT | 3D view |
| VTK | 9.7.3 | BSD-3-Clause | 3D rendering |
| ReportLab | 5.2.0 | BSD | PDF |
| arabic-reshaper | 3.1.0 | MIT | Arabic text in PDF |
| python-bidi | 0.6.12 | LGPL | Arabic text in PDF |
| openpyxl | 3.1.5 | MIT | XLSX |
| PySide6 (Qt) | 6.12.1 | LGPL-3.0 (or GPL) | Studio |
| QtPy | 2.4.3 | MIT | Studio |
| pygls, lsprotocol | 3.0.0, 2025.0.0 | Apache-2.0, MIT | language server |

Development only: pytest (MIT), PyInstaller (GPL-2.0 with an exception that allows distributing the built programs).

**LGPL components.** Qt, PySide6, GEOS and python-bidi are shipped as separate files in the `_internal` folder, so they can be replaced with other versions. Whoever distributes PROBIX must keep that possibility.

Fonts are not shipped, apart from DejaVu Sans, which comes with Matplotlib. On Windows, PROBIX uses the installed Segoe UI and Tahoma.

The Windows build copies the licence files that each package provides into `_internal\licenses`. Libraries compiled into those packages may carry further notices; have the whole set reviewed before a public release.
