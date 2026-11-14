# Architecture

Arcadian SkyTracker is a React/Vite frontend backed by a FastAPI service. It has two explicit data paths: Live Mode searches NASA/IPAC IRSA and requests SPHEREx FITS products; Demo Mode reads a local, preloaded bundle of real SPHEREx cutouts. The optional Scientific Detection Lab is a third, controlled synthetic experiment path. It is hidden unless `VITE_ENABLE_DETECTION_LAB=true` is set when Vite starts.

## User workflow

1. In Live Mode, [Aladin Lite](https://github.com/cds-astro/aladin-lite) displays a DSS2 optical sky background. A map click or entered ICRS coordinates selects a sky position. [`frontend/src/components/SkyMap.jsx`](../frontend/src/components/SkyMap.jsx) loads Aladin and network survey tiles; the atlas is not part of the offline bundle.
2. [`GET /api/observations`](../backend/app/main.py) asks IRSA for SPHEREx records whose published footprint contains the point. Detector and whole-product wavelength-bound filters are optional. The result is bounded to 100 records and reports truncation; it is not an exhaustive survey.
3. The [image service](../backend/app/image_service.py) resolves an observation's DataLink or image-server URL, downloads a bounded FITS product or cutout, retains the original bytes in a local cache, and generates a display PNG. [`frontend/src/components/ImageInspector.jsx`](../frontend/src/components/ImageInspector.jsx) offers pixel, celestial WCS and available approximate spectral readouts. The inspector requests a cutout by default; a full detector file is an explicit choice.
4. [`frontend/src/components/TemporalImageExplorer.jsx`](../frontend/src/components/TemporalImageExplorer.jsx) orders frames by their archive UTC timestamps. Each slider step represents one observation, not a simulated or equally spaced epoch. Images are loaded on demand. The slider alone does not register images or detect changes.
5. The comparison panel selects two real FITS inputs. [`POST /api/compare`](../backend/app/compare_api.py) uses the same analysis for live cutouts and verified local demo FITS. It returns side-by-side and blink previews, compatibility reasons, and a signed visual difference only when the visual subtraction gate permits one. See [Scientific methodology](scientific-methodology.md).

Vite proxies `/api` to FastAPI. The application has no database or user accounts. FITS decoding and comparison run in an isolated worker with resource limits. Downloads are restricted to the allowed IRSA SPHEREx host and paths, checked through redirects, and bounded by bytes and time. Cache entries, concurrency and wait time are bounded; an abort in the browser does not necessarily cancel a synchronous backend download. See [`image_download.py`](../backend/app/image_download.py), [`fits_worker.py`](../backend/app/fits_worker.py), and [`compare_service.py`](../backend/app/compare_service.py) for exact settings and error handling.

## Offline demonstration

[`frontend/public/demo/manifest.json`](../frontend/public/demo/manifest.json) lists **60 preserved real FITS cutouts** across M101 (3), M31 (18), Barnard's Star (21) and 3I/ATLAS (18). Each entry records an observation ID, UTC time, detector, IRSA source URL, local asset paths and checksums. PNGs are independently stretched previews; scientific pixel values remain in the original FITS. [`demoAdapter.js`](../frontend/src/demoAdapter.js) loads local metadata and previews without a live IRSA query. [`backend/app/demo.py`](../backend/app/demo.py) verifies local FITS before pixel reads, and the comparison service verifies them before analysis.

Demo Mode requires a local web server; pixel inspection, comparison and prediction-centered tracking views also require FastAPI. It does not make a remote website available offline or provide an offline Aladin sky atlas. Static previews and the manifest do not require IRSA. The bundle's local hashes establish byte consistency with its manifest, not independent authentication of its archive origin.

The prepared observations and selection rules are recorded in [`demo/targets.json`](../demo/targets.json), [`demo/plans/`](../demo/plans/) and [`demo/discovery/`](../demo/discovery/). M31 samples three survey passes. Barnard's Star samples three epochs and mixes QR2 and QR3 across epochs; equal photometric calibration across releases is not established. The 3I/ATLAS sequence contains real images from 14 December 2025 with per-exposure **predicted** positions. No image-based comet motion is certified.

## Reproduce the bundle checks

From the repository root, with the pinned dependencies installed:

```bash
.venv/bin/python scripts/prepare_demo.py --validate frontend/public/demo
.venv/bin/python scripts/validate_demo_science.py frontend/public/demo
```

The first command checks manifest and asset identities and hashes. The second also checks FITS structure, timestamps, image dimensions, WCS placement and available saved discovery provenance. To rebuild without replacing the committed bundle, prepare into a **new** directory:

```bash
.venv/bin/python scripts/prepare_demo.py --config demo/targets.json --output /tmp/skytracker-demo-review
```

Preparation reads preserved local FITS and source records; acquisition is a separate network workflow in [`scripts/acquire_demo_targets.py`](../scripts/acquire_demo_targets.py). The committed bundle and the preserved inputs should remain untouched during review. See [Data sources](data-sources.md) and [Validation and limitations](validation-and-limitations.md).
