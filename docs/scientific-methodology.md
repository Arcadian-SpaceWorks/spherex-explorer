# Scientific methodology

Arcadian SkyTracker separates **real observations**, **visual comparison**, **predictions**, and **synthetic validation**. A difference image is a diagnostic residual; the application does not currently certify an astrophysical transient, variable source, measured comet motion or calibrated brightness change.

## Observation time and spectral information

Live observation times come from IRSA ObsCore `t_min` (MJD, converted to UTC). Demo times are checked against FITS `DATE-OBS` and `TIMESYS=UTC`. [`chronologicalFrames`](../frontend/src/timeline.js) sorts dated records and places undated records last. Slider positions represent observations, not uniform elapsed-time bins.

The detector name is not a single wavelength. SPHEREx linear variable filters change effective wavelength across an image. Search filtering uses ObsCore `em_min`/`em_max` in **metres**, which describe whole-product bounds; unknown bounds remain explicitly unknown. The comparison reads the approximate wavelength at the target pixel from the FITS `WCS-WAVE` alternate WCS before cutting or reprojection. A target-pixel match does not establish equivalent calibrated response across the analysis region. The official [SPHEREx data-products guide](https://caltech-ipac.github.io/spherex-archive-documentation/spherex-data-products/) distinguishes visualization WCS from calibrated spectral maps such as CWAVE/CBAND.

## Comparing two real images

[`load_frame`](../backend/app/analysis/compare.py) reads the science IMAGE, celestial WCS, flags, FITS time, approximate target wavelength, units and available variance/PSF diagnostics. [`align`](../backend/app/analysis/compare.py) bilinearly reprojects masked frames onto a common north-up ICRS TAN grid. Invalid or flagged input pixels are excluded from interpolated valid coverage. Reprojection is not independent registration against identified stationary sources.

[`validate`](../backend/app/analysis/compare.py) applies these rules for a **time-mode visual subtraction**:

| Check | Current behavior |
| --- | --- |
| Identity and time | Different observation IDs; timestamps present; at least one hour apart. |
| Detector and target wavelength | Same detector and approximate target wavelengths within 0.02 µm. Unknown or more distant wavelengths permit viewing/blinking but block subtraction. |
| Shared valid sky area | At least 90% of the comparison grid must be valid in both images. |
| Brightness units | Both IMAGE arrays must use `MJy/sr`; incompatible or missing units block subtraction. |

In wavelength mode, images must be from the same exposure or within one hour and differ in target wavelength; they are never subtracted. For an accepted time pair, [`difference`](../backend/app/analysis/compare.py) computes **B − scale × A − median background offset** on the shared valid area. Optional core-based scale matching is a display/engineering option, not a validated photometric calibration. The reported MAD residual spread is not calibrated source uncertainty. The two images share a display stretch only when subtraction is allowed; otherwise each is stretched separately.

PSF information is **measured and displayed, not matched or used as an eligibility gate**. [`local_psf`](../backend/app/analysis/diagnostics.py) selects a model plane near the target and reports moments where possible; it does not establish field-wide PSF equivalence or measured source sharpness. The pipeline can propagate diagonal variance through bilinear interpolation under independent-pixel assumptions, but it does not model covariance, background-fit error, PSF convolution or relative calibration uncertainty. [`assess_real_pair`](../backend/app/analysis/real_assessment.py) marks calibrated spectral response, PSF matching, independent registration and relative photometric calibration unverified. Thus [`detect_changes`](../backend/app/analysis/detection.py) returns **unavailable** for current real-observation comparisons, even if a visual difference is produced. Empty real candidate lists must not be read as evidence that the sky was unchanged.

## Measured examples and their limits

The preserved [real-pair results](real-pair-results.json) record ten historical local comparisons: seven pairs of bundled M31/M101 FITS plus three optional M101 D2 cache pairs. Three yielded exploratory visual subtractions: M31 D1 (2025-12-31 versus 2026-07-10, target wavelengths 0.894571/0.893465 µm, 98.59% overlap), M31 D4 (2.979926/2.975124 µm, 94.34%), and a cache-dependent M101 D2 pair (1.506419/1.489988 µm, 98.45%). None yielded scientifically eligible source screening. The cache-dependent case requires the original cached files to reproduce; the JSON is a historical measured record, not a current live-archive run. Re-run bundled pairs read-only with `.venv/bin/python scripts/smoke_real_comparison.py`.

For 3I/ATLAS, the 18 bundled real frames represent 12 exposure IDs and 13 exact UTC timestamps over 3.3273 hours on 14 December 2025. The official IRSA ephemeris predicts 581.80 arcseconds between the first and last positions. [`verified_prediction`](../backend/app/analysis/moving_target.py) checks the saved IRSA table; local image checks find 17 unconfirmed and one ambiguous excess near predictions. These are not independently identified comet detections or measured motion. Wavelength changes and unvalidated photometry prevent an activity or brightening claim. The per-frame record is [comet-validation-results.json](comet-validation-results.json); reproduce it with `.venv/bin/python scripts/validate_comet_demo.py`. See the [official IRSA comet collection](https://irsa.ipac.caltech.edu/data/SPHEREx/docs/comet3iatlas/index.html).

## Controlled synthetic experiment

The optional [Scientific Detection Lab](../backend/app/analysis/validation_demo.py) uses one checksum-verified **real M31 FITS background** (observation `2025W28_1B_0480_4`, D1), then creates two arrays with independently seeded **synthetic Gaussian noise**. It injects a synthetic circular Gaussian signal into one copy (and, for the brightness experiment, a synthetic baseline into both). The Gaussian is **not** the archive PSF. There is no second real observation or simulated observation date. The detector computes residuals, a median offset, empirical MAD noise, and connected candidate regions. It is genuine local computation, with deterministic seeds and API caching, but tests only controlled software localization on a fixed background. Empirical scores are not Gaussian significance or false-alarm probabilities.

The three experiments are brightness change, transient and no change, with seeds 0–4. The saved engineering record and current local rerun show all five positive injections recovered in each positive experiment and zero candidates in all five no-change runs. This small fixed-location sample does not establish survey completeness or a general false-positive rate. Reproduce with `.venv/bin/python scripts/validate_detection_demo.py`; API input is limited to named experiments and seeds 0–4. The lab is hidden in the ordinary visitor UI and cannot authorize real-observation detections.
