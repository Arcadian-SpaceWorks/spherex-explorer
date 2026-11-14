# Validation and limitations

## Current local verification

The following checks were run on the repository on **14 November 2026** for the submission review. They are local checks of the current checkout, not evidence of continuous availability of external services.

| Check | Command and result | What it establishes |
| --- | --- | --- |
| Backend suite | `PYTHONDONTWRITEBYTECODE=1 .venv/bin/python -m pytest backend/tests -q -p no:cacheprovider` — **249 passed**, one Starlette/TestClient deprecation warning. FastAPI `TestClient` stalled inside the restricted sandbox; the complete suite passed when rerun outside it. | API contracts, FITS and cutout handling, comparison gates, detection restrictions, offline bundle paths and controlled lab tests, mostly with fixtures or local files. |
| Frontend unit suite | `npm --prefix frontend test` — **9 test files passed**. | Timeline, comparison helpers, demo adapter, wavelengths and other client logic. |
| Published bundle audit | `.venv/bin/python scripts/validate_demo_science.py frontend/public/demo` — **60 science FITS/PNG pairs verified offline**. | Local checksums, manifest identity, FITS structure and time, preview integrity, WCS inclusion and available saved discovery provenance. |
| Controlled injections | `.venv/bin/python scripts/validate_detection_demo.py` — **5/5 brightness, 5/5 transient and 5/5 no-change criteria met**. | Deterministic synthetic signal recovery or absence of candidates on one real background; no real change detection. |
| Comet local assessment | `.venv/bin/python scripts/validate_comet_demo.py` — completed; report says `measured_comet_motion: null` and `calibrated_brightness_change: null`. | Saved predicted positions and local image diagnostics, not an image-based orbit or activity measurement. |

The commands above do not make a new IRSA request. The live TAP and cutout paths have implementation and mocked/error-path tests; **live archive availability and a fresh remote cutout were not reverified in this review**. Earlier development records reported a live D2 product (`2026W26_1A_0500_1`, 71,637,120 FITS bytes) resolved through DataLink, and a bounded M31 D3 cutout (`2026W32_2A_0201_1`, 12 × 12 science pixels, about 3,943 KiB). Those are **historical transfer observations**, not measurements made for this documentation update or guarantees of future service time. An earlier full relevant browser run recorded 43 passed and four skipped with live metadata search excluded; it was not rerun here. Run `npm --prefix frontend run build` and `npm --prefix frontend run test:browser` for a current deployment check; the standard browser suite includes network-dependent map and metadata tests, while live FITS download tests require `SKYTRACKER_LIVE_FITS=1`.

## Evidence and reproduction

- The current demo inventory and archived source references are in [`frontend/public/demo/manifest.json`](../frontend/public/demo/manifest.json), [`demo/targets.json`](../demo/targets.json), [`demo/discovery/`](../demo/discovery/) and [`demo/source-records/`](../demo/source-records/). Hashes demonstrate local consistency, not an independent IRSA signature.
- [Real-pair results](real-pair-results.json) preserve measured IDs, UTC times, approximate wavelengths, overlap, checksums and diagnostics from earlier local runs. [`scripts/smoke_real_comparison.py`](../scripts/smoke_real_comparison.py) recomputes bundled pairs; `--include-cache` additionally needs the optional M101 D2 cache originals.
- [Comet results](comet-validation-results.json) preserve per-frame predictions, local excess diagnostics and source hashes. [`scripts/validate_comet_demo.py`](../scripts/validate_comet_demo.py) recomputes them from bundled real FITS and the saved official ephemeris table.
- [`scripts/validate_detection_demo.py`](../scripts/validate_detection_demo.py) recomputes synthetic lab experiments. The lab's reference and modified arrays derive from one real observation and added synthetic noise/signals.
- [`backend/tests/test_real_assessment.py`](../backend/tests/test_real_assessment.py) checks a bundled independent-epoch pair and asserts that its visual difference is available while scientific candidate screening remains unavailable. [`backend/tests/test_validation_demo.py`](../backend/tests/test_validation_demo.py) tests synthetic recovery, thresholds, masks, units and API isolation.

## Scientific interpretation limits

| Topic | What the current application establishes | What remains unverified |
| --- | --- | --- |
| Observation times | Archive/FITS UTC timestamps and chronological presentation. | A slider step is not a uniform time interval or proof of independent astrophysical variability. |
| Wavelength | Whole-product archive bounds for search; approximate target-pixel WCS-WAVE values for comparison gating. | Calibrated spatial spectral-response equivalence across the region; CWAVE/CBAND science maps are not integrated. |
| Image subtraction | Masked WCS reprojection, overlap and `MJy/sr` unit gate, median background adjustment and signed visual residual. | Independent stationary-source registration, matched photometric calibration, robust extended-source subtraction and calibrated variability. |
| PSF and uncertainty | Local PSF model moments and bounded diagonal variance diagnostics when available. | Validated PSF matching, correlated noise, calibration/systematic errors and calibrated detection significance. |
| Transient detection | Controlled synthetic residual extraction and localization in the optional lab. | Scientifically reliable candidate extraction, source identity, false-alarm rate or completeness on independent real observations. |
| Moving targets | Official predicted 3I/ATLAS positions and local image checks near them. | Independently measured comet positions, motion, coma change or calibrated brightening. |

The app is suitable for visual exploration and preliminary assessment. A permitted visual subtraction is **not** an astronomical discovery. Further work needs calibrated spectral products, PSF treatment, independent astrometric and photometric checks, and uncertainty propagation before physical change claims can be made. The [IRSA SPHEREx product documentation](https://caltech-ipac.github.io/spherex-archive-documentation/spherex-data-products/) and [spectrophotometry guidance](https://irsa.ipac.caltech.edu/onlinehelp/spherex/spherex/sp.html) provide the relevant archive context.
