# Intact Protein Mass Analyser

Browser tool that deconvolves ESI mass spectra of intact proteins from m/z to neutral **average** mass.
Everything runs client-side; data never leave the browser.

**Live:** https://elwy-abdelkader.github.io/intact-protein-mass-analyser/

- Opens Thermo `.raw` files directly (RAW format v64/v66, profile MS1) with an independent JavaScript decoder — no Thermo software or libraries. Also accepts text spectra (e.g. Qual Browser *Export > Clipboard (Exact Mass)*).
- Select the elution window on the TIC; scans are averaged after per-scan frequency→m/z calibration.
- Charge-smoothed Richardson–Lucy deconvolution (suppresses 2M / M/2 harmonics).
- Peaks reported as apex and intensity-weighted average mass; matching against known modification / adduct mass shifts (average masses) plus user-defined shifts.
- Exports: CSV (spectra, peaks, charge map, TIC), SVG/PNG figures (journal style), JSON parameters.

Validated on an Orbitrap Fusion run: average mass from the `.raw` file 41,091.50 Da vs 41,091.52 Da from the Qual Browser export of the same scans.

## Licence
Apache License 2.0 (see `LICENSE`).

## Third-party notice
The `.raw` reading code is a JavaScript port of parts of **OpenTFRaw** (https://github.com/Sigilweaver/OpenTFRaw), licensed under the Apache License 2.0. See `NOTICE`.
Thermo, Xcalibur and Orbitrap are trademarks of Thermo Fisher Scientific; this project is not affiliated with or endorsed by Thermo Fisher Scientific.
