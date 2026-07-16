# EosUV Project Roadmap

## Overview

SN Eos (2024aijd, https://www.wis-tns.org/object/2024aijd) is a supernova at
**z = 5.13**, gravitationally lensed by a foreground galaxy cluster. The cluster
lens model predicts 5 total images (101.1–101.5); this project uses only the
two brightest/cleanest, **101.1** (fainter, less magnified) and **101.2**
(brighter, more magnified).

We have HST **F814W** and **F110W** photometry of both images, which at
z = 5.13 sample **rest-frame UV**. The goal is to fit a grid of SNEC CSM
(circumstellar-interaction) explosion models to this photometry to constrain
the physical parameters of the explosion.

## Data inventory

### Photometry — `data/photometry/`

- `f814w_1_photom_comb.txt`, `f814w_2_photom_comb.txt` — F814W photometry for
  images 101.1 and 101.2 respectively.
- `f110w_1_photom_comb.txt`, `f110w_2_photom_comb.txt` — F110W photometry for
  images 101.1 and 101.2 respectively.
- `hst_combined_starred_phot_2.txt` — combined F814W + F110W photometry for
  image 101.2.

Columns: `ra dec flux fluxerr band mag magerr zp zpsys mjd`.

Each file's first row is a pre-explosion reference epoch (MJD ~56027,
`mag = nan`) used as a baseline; real detections run roughly MJD 60380–60390.

### Models — `data/models/SNEC_CSM_light_curves/`

SNEC thermal-bomb CSM-interaction explosion models (Piro/Haynie-style), on a
grid:

```
energy{0.3,0.6,1.0,3.0}e51 / D{0.8,1.0,2.5,5.0,7.5}e17,1.0e18 / R{1500,1700,1900,2100,2300,2500,2700}
```

4 energies × 6 CSM-density values × 7 progenitor initial radii = **168
models**. Confirmed from `info.dat` (e.g. `energy0.3e51/D0.8e17/1500/info.dat`
and `energy0.3e51/D2.5e17/1500/info.dat` both report
`Initial radius = 1500.02 solar radii`) — the bottom-level directory name is
the **progenitor initial radius in solar radii**, not temperature (an earlier,
unverified guess).

`D{...}e17` is the CSM density-scaling parameter `K` (in ρ(r) = K·r⁻², units
g/cm), confirmed via the `profile_name` path embedded in each `parameters`
file (e.g. `.../m14.5_K2.5e17_R1500/...`). Note: this doesn't always match
exactly — `D0.8e17`'s `parameters` file actually references `K0.75e17`, while
`D2.5e17` matches its `K2.5e17` exactly. The mismatch isn't systematic (only
seen so far on the non-"round" bin); treat directory names as nominal grid
labels and double-check the actual `K` value in `parameters` before using it
quantitatively in Stage 2.

Each leaf directory contains:

- `parameters` — SNEC run config (explosion mechanism, energy, grid, EOS, etc.)
- `info.dat` — run metadata
- `lum_observed.dat` — 2 columns: time since explosion (s), bolometric
  luminosity (erg/s)
- `magnitudes.dat` — time-series of synthetic **absolute AB magnitudes**, one
  row per output time. Column 0 is time (s) since explosion; column 1 is
  currently unmapped/unused. Columns 2–16 map to bands as:

  ```python
  midx = {'u':2, 'g':3, 'r':4, 'i':5, 'z':6, 'U':7, 'b':8, 'v':9, 'R':10,
          'I':11, 'NUV':12, 'FUV':13, 'w1':14, 'm2':15, 'w2':16}
  ```

Note: model magnitudes are **absolute** AB mag; observed photometry is
**apparent** AB mag. Converting between the two requires distance modulus,
lensing magnification, and redshift — see Open Decisions below.

### Notebooks — `notebooks/`

- `01_prototype_fit.ipynb` — currently empty, reserved for prototyping.
- `agentic_code.txt` — append-only scratchpad for Claude-proposed code
  snippets (see Working Conventions).

## Science goals (staged)

**Stage 1 — Quick-look overlay.** Convert model absolute magnitudes to
apparent magnitudes for a few representative grid points (using placeholder
choices for the open decisions below), overlay against the observed
photometry for both images, and sanity-check that the model grid brackets the
data in timing and brightness. No formal statistics yet.

**Stage 2 — Formal grid fit.** Compute a goodness-of-fit statistic (e.g.
chi-square) over the full 168-model grid (and/or an interpolated version of
it) against the observed photometry, and report best-fit parameters
(explosion energy, CSM density, progenitor initial radius) with confidence
intervals/contours.

## Open methodological decisions (TBD)

These were deliberately deferred and should be resolved before Stage 2 (and
ideally before trusting Stage 1 quantitatively):

1. **Magnification handling.** How to treat the 101.1/101.2 magnification
   factors from the cluster lens model — fixed values, priors, or free
   nuisance parameters. Deferred.
2. **Band synthesis / k-correction.** The model's native bands
   (u,g,r,i,z,U,b,v,R,I,NUV,FUV,w1,m2,w2) don't line up exactly with
   observed-frame F814W/F110W redshifted to rest-frame. Candidate approaches
   discussed: (a) log-interpolate the tabulated band magnitudes vs. rest
   wavelength to get a monochromatic AB mag at
   λ_rest = λ_obs / (1+z), or (b) request full synthetic spectra from the
   model author to do proper bandpass synthesis through the actual HST
   throughput curves. Deferred.
3. **Explosion epoch (t0).** Whether t0 is externally constrained (e.g. via
   last-nondetection/first-detection) and can be fixed/tightly-priored, or
   must be a free parameter in the fit. Deferred.
4. **Cosmology.** Which cosmology to assume for the distance modulus at
   z = 5.13 (e.g. Planck18, or matching whatever the cluster lens model paper
   used). Deferred.

## Working conventions

Per `CLAUDE.md`:

- Do not edit files in `notebooks/` directly.
- Proposed code goes into `notebooks/agentic_code.txt`, appended (never
  overwritten), each entry timestamped with a one-line comment header
  explaining what it does and why. Small, single-purpose snippets preferred
  over large rewrites.
- Before writing or creating any file (this roadmap included), confirm with
  the user first.

## Rough milestone checklist

- [ ] Resolve open decisions 1–4 above (or set explicit placeholder values
      for Stage 1)
- [ ] Write snippet: load + parse photometry files into a common table
- [ ] Write snippet: load + parse a single model's `magnitudes.dat` /
      `lum_observed.dat`
- [ ] Write snippet: absolute → apparent magnitude conversion (distance
      modulus + magnification, placeholder k-correction)
- [ ] Stage 1: overlay plot, model grid vs. observed photometry (both images,
      both bands)
- [ ] Decide fit statistic and grid/interpolation strategy for Stage 2
- [ ] Stage 2: full grid fit + parameter constraints