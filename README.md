# OBN PZ Explorer

**Live application:** [Launch OBN PZ Explorer](https://amham2018.github.io/OBN-PZ-Explorer/)

**Version:** 1.0.0-rc.1 · Created by Ameur Hamdane

A standalone educational ocean-bottom-node (OBN) seismic modeling application. Open `index.html` in a modern browser; no external scripts, build tools, data collection or network access are needed for the simulation.

## Explorer views

- **PZ separation:** idealized acoustic arrivals, impedance-scaled vertical velocity, P/Z calibration and wavefield separation.
- **Obliquity correction:** direct arrival geometry, angle-dependent correction and common-node gather.
- **Noise:** illustrative shear and related disturbances on Z.
- **Geophone response:** moving-coil geophone and hydrophone transfer functions, regularized complex matching, DA-only common-node QC and windowed spectra.

All four views share source wavelet, sampling interval, water depth, source depth, maximum offset, water sound speed and density as applicable. The shared source-frequency default is 25 Hz (the original PZ default). Available signatures are Gaussian sine, Ricker, Ormsby and Klauder. The sensor response plot incidence angle is a separate theoretical setting; gather conversion uses offset-dependent DA incidence.

## Scientific conventions and limitations

- Downward velocity is positive; recorded pressure has the opposite sign to physical pressure. For a single downgoing acoustic wave, the pressure-to-vertical-velocity ratio is `K = -rho*c/cos(theta)`; the upgoing sign reverses. The sensor gather uses only downgoing DA.
- Geophone voltage transfer is `G(s)=Sg*s²/(s²+2*zeta*w0*s+w0²)`. Hydrophone sensitivity includes an optional first-order high-pass. The matching filter is `F=W*H*K*conj(G)/(|G|²+(epsilon*Sg)²)`.
- Acquisition sampling is shared (0.5, 1, 2, 4 or 8 ms); Nyquist is `500/dt_ms` Hz. Continuous display uses interpolation of acquisition-grid samples. Sensor traces use interpolated arrival-centered templates, not a full propagating-wave simulation. The sensor FFT enforces real-valued time traces at DC and Nyquist.
- Optional source anti-alias filtering uses a cosine transition from 0.8 Nyquist to Nyquist on the internally sampled wavelet. This is a finite-length approximate source band-limit, not a guaranteed anti-alias filter for every modeled shear/noise component or all interpolation artifacts. Source bandwidth for Gaussian sine and Ricker is a heuristic, not a hard cutoff. Separate illustrative shear-noise signatures remain unchanged.
- Sensor noise is a deterministic periodic multitone template, with tones below Nyquist, mean removed and RMS normalized over the template. Local windows need not have exactly the requested RMS. Noise is not a field-calibrated stochastic model.
- Spectral QC uses the acquisition time grid, rejects windows with fewer than four samples or no shot, applies the selected taper, and uses up to 96 uniformly spaced selected shots. Amplitude is RMS spectral amplitude in dB re 1 V. DA-aligned individual phase is displayed as absolute wrapped phase (0–180°); this loses signed phase information. The additional signed matched/reference cross-spectrum phase is computed from the summed per-shot cross-products and masked at negligible cross-spectrum energy. It is not a coherence estimate. The normalized time-domain RMS error is calculated within the tapered window.
- The acoustic/elastic interfaces, transmission, spreading and shear-related signatures are simplified educational approximations. Real OBN coupling, elastic boundary conditions, mixed arrival matching, instrument poles/zeros, spatial aliasing and calibration require a more complete model. No field-data validation has been performed.
- Dense gathers at extreme geometry may be slow; optimization was intentionally excluded from this release.

## References

References retained from the original explorer (external link availability not revalidated):

- Thigpen, Dalby & Landrum (1975), SEG impulse polarity standard: https://seg.org/wp-content/uploads/2025/11/seg_polarity_1975.pdf
- Brown et al. (2000), acquisition polarity standard for multicomponent seismic data: https://www.crewes.org/Documents/ResearchReports/2000/2000-07c.pdf
- Barak (2011), Stanford Exploration Project, PZ summation: https://sepwww.stanford.edu/data/media/public/docs/sep145/ohad1/paper_html/node2.html
- Yilmaz, *Seismic Data Analysis*, Processing of PP data: https://wiki.seg.org/wiki/Processing_of_PP_data
- Menke, geophone poles, zeros and sensitivity (reference in the earlier explorer): https://www.ldeo.columbia.edu/~menke/www_users_menke/research_notes/menke_research_note167.pdf

## Tests

`python -m pip install playwright`, then `python -m playwright install chromium`, then `python tests/regression.py` (or set `CHROMIUM_PATH` to a local Chromium executable).

The test exercises desktop and narrow mobile-sized Chromium viewports, tabs, sampling, source wavelets, gather modes, component selection, invalid FFT windows, shared parameters, reset and noise RMS. It is a functional regression, not a full visual accessibility or cross-browser certification. See `tests/results.txt` for the captured run.

## GitHub Pages deployment

1. Create or identify the intended **OBN-PZ-Explorer** repository. Do not replace a different project.
2. Retain the [MIT License](LICENSE) and copyright notice when redistributing the software.
3. Commit this directory's contents (not the enclosing directory) to the repository's `main` branch. `index.html` must be at the publishing root.
4. In GitHub repository Settings → Pages, choose Deploy from a branch, `main`, `/ (root)`, then Save.
5. Confirm the Pages deployment succeeded and open the URL shown by GitHub. Search indexing is permitted by the HTML metadata; actual search inclusion is not guaranteed.

The application is hosted through GitHub Pages.

## License

Copyright © 2026 Ameur Hamdane.

The software and its associated original documentation are released under the [MIT License](LICENSE). Reuse, modification and redistribution, including commercial use, are permitted subject to retaining the copyright and license notices. The software is provided as is, without warranty. External scientific publications and linked resources retain their respective rights and are not relicensed by this repository.
