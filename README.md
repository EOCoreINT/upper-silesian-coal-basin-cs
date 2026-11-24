# Upper Silesian Coal Basin: mining subsidence with one radar, five methods

> **Private research repository.** It contains unpublished PhysInSAR results. Do not make it public, or share the
> figures and numbers, until the co-authors have agreed.

Longwall coal mining under the Upper Silesian Coal Basin in southern Poland creates subsidence troughs a few hundred
metres to a few kilometres across that sink by decimetres a year while a panel is mined. The troughs are fast and
sharp, and they sit in farmland and woodland that lose radar coherence within weeks. Between two Sentinel-1 images
12 days apart the ground can move more than the phase can show without ambiguity, so this is where phase unwrapping
is expected to fail.

**The question.** On the same C-band data, does fitting the wrapped phase directly (**PhysInSAR**) give a better
velocity map than unwrapping each interferogram, with SNAPHU or with the learned unwrapper **pyunwrap**, and then
fitting a rate per pixel? With one wavelength and one geometry, this is the hardest test for PhysInSAR: its design
relies on a second geometry or L-band, so this site is the C-band-only ablation.

![LOS velocity profiles through the three fastest troughs](figures/05_trough_profiles.png)
*West–east (left) and south–north (right) profiles of line-of-sight velocity through the three fastest troughs,
for all five methods, with the aliasing limits of 12-day and 24-day pairs (dotted).*

## Key results

**Trough rates.** At the centres of the ten fastest troughs, SNAPHU with a per-pixel rate fit measures 168 to
336 mm/yr in the line of sight; seven of them are above the 24-day pairs' aliasing limit (211 mm/yr). PhysInSAR
finds deeper troughs: 234 to 541 mm/yr at the same ten centres.

**Unwrappers on the same interferograms** (closure: % of cell triplets with a whole-cycle error; hold-out: mean
cosine of the held-out phase misfit, six folds, 1 = perfect):

| Method | Closure, all | Closure, troughs | Hold-out, scene | Hold-out, trough cores |
|---|---|---|---|---|
| SNAPHU + rate fit (100 m grid) | **24.8 %** | **31.3 %** | **0.242** | 0.239 |
| SNAPHU (native ~30 m pixels) | 35.3 % | 37.6 % | 0.236 | 0.239 |
| pyunwrap | 49.7 % | 51.8 % | 0.208 | 0.238 |
| Hybrid (pyunwrap + SNAPHU) | 40.1 % | 43.5 % | 0.226 | 0.240 |
| pyunwrap, long wavelengths from SNAPHU | 32.2 % | – | 0.234 | **0.241** |

**Is PhysInSAR's deeper trough real?** In a six-fold cross-validated hold-out inside the ten trough cores, PhysInSAR
predicts the held-out interferograms better than SNAPHU on the 100 m grid at 6 of 10 troughs (mean gain +0.014,
standard error 0.007, 60 comparisons), than SNAPHU at native pixels at 7 of 10 (+0.015 ± 0.005) and than the hybrid
at 8 of 10 (+0.014 ± 0.006). But the depth is not settled: across seeds, start-up settings and Fourier scales the
trough centres move by up to 345 mm/yr.

**pyunwrap.** Alone it drifts across the scene (83 mm/yr RMS against SNAPHU at large scale) and has the most closure
errors. Taking the long wavelengths from SNAPHU and keeping pyunwrap's local cycle counts removes the drift
(2.5 mm/yr) and brings its closure errors below SNAPHU's on the same pixels (32.2 % against 35.3 %), with the same
hold-out score. Choosing between SNAPHU and that combination cell by cell, where SNAPHU's closure fails, reaches
27.9 % and beats native SNAPHU at 6 of 10 troughs.

![Velocity maps of the five methods](figures/04_velocity_five_methods.png)
*Top: LOS velocity from PhysInSAR, SNAPHU + rate fit, SNAPHU at native pixels, pyunwrap and the hybrid. Bottom: mean
coherence and each method minus PhysInSAR.*

## What I learned

* **Closure and hold-out answer different questions.** Closure finds inconsistent cycles; hold-out finds wrong
  motion. An unwrapper that adds too few cycles everywhere can close perfectly, so neither test alone is enough.
* **The learned unwrapper's weakness was the large scale, not the local cycle count.** Borrowing the long wavelengths
  from SNAPHU fixed it without retraining.
* **Without ground truth, a deeper trough is a hypothesis.** Cross-validation slightly favours PhysInSAR, but the
  depth depends on the fit settings; EGMS or a second track is needed to decide.

## Data

* **Sentinel-1A and 1B**, ascending relative orbit 175, 1 April – 31 December 2017: 44 dates with precise orbits.
* **82 interferograms** of 12, 24 and 36 days between dates of the same satellite, formed by pygeofetch without
  filtering; 81 kept after dropping one without signal. Median phase coherence 0.10.
* **Area:** the Rybnik–Jastrzębie–Knurów mining district, fit box `(18.40, 50.05, 18.80, 50.25)`, about 29 × 22 km.
* **Downloads** in seven batches with pygeofetch's streaming clean-up: each downloaded archive is deleted as soon as
  every pair that needs it is saved and verified. Scenes on the external drive are used in place and never deleted.

## Methods

| Method | Input | Velocity |
|---|---|---|
| PhysInSAR | wrapped phase on the 100 m grid | fitted directly |
| SNAPHU + rate fit | the same grid | per-cell rate + DEM error |
| SNAPHU (native pixels) | each interferogram at ~30 m, the pyunwrap input | the same rate fit, after averaging into the grid |
| pyunwrap | identical to the line above | the same |
| Hybrid (pyunwrap + SNAPHU) | identical; the rule stored in the model bundle | the same |

There is no ground truth, so the methods are compared by trough rates against C-band's aliasing limits (422 mm/yr for
12-day pairs, 211 for 24-day pairs), by triplet closure overall, at low coherence and inside the troughs, and by a
hold-out test. pyunwrap was trained on Mexico City-like data, so Silesia is a transfer test.

## More figures

| | |
|---|---|
| ![First look](figures/01_first_look.png) | ![LOS rate without unwrapping](figures/02_los_rate_without_unwrapping.png) |
| One interferogram, mean coherence and backscatter | LOS rate from 12-day pairs, read without unwrapping |
| ![pyunwrap vs SNAPHU](figures/03_pyunwrap_vs_snaphu_low_coherence.png) | |
| A low-coherence pair: input phase, coherence, pyunwrap minus SNAPHU in cycles, and where the hybrid takes the model | |

## Run it

**Requirements.** Python 3.12 or newer, [pygeofetch](https://github.com/EOCoreINT/pygeofetch) ≥ 2.7.2, PhysInSAR
(private; install from your clone), SNAPHU on the PATH, and for section 9b pyunwrap with its model bundle
(`PU_CHECKPOINT`) and `realistic_insar.py` from the training notebooks (`PU_REALISTIC_INSAR_DIR`). Set
`RUN_PYUNWRAP: false` to skip it. Account: Copernicus Data Space, only for downloads.

```bash
conda env create -f environment.yml          # edit the PhysInSAR path in it first
conda activate upper-silesia-mining-subsidence
cp config.example.yaml config.yaml           # your drive, work folder and switches
jupyter lab upper_silesia.ipynb
```

* **config.yaml** overrides the settings marked `cfg(...)` in section 0: data folders, downloads, streaming
  clean-up, batch size and the optional steps. Derived folders follow `EXTERNAL_DIRS` and `WORK_DIR` automatically.
  It is in `.gitignore`.
* **Credentials** are stored once per machine by pygeofetch and never written into the notebook.
* **Resume:** re-running skips finished pairs, also after their downloaded scenes have been deleted.
* **Without the drive:** `python -m physinsar.synthetic.stacks.mining /tmp/silesia_test` writes a synthetic stack
  with two mining troughs in pygeofetch's format; run the notebook without the cells tagged `acquisition`.

## Repository layout

```
upper_silesia.ipynb     the notebook, with the outputs of the last full run
config.example.yaml     local settings to copy to config.yaml
environment.yml         conda environment
requirements.txt        pip requirements
figures/                figures from the notebook, used in this README
```

## Next steps

* Compare with EGMS for the same track and months (section 11 reads EGMS CSVs).
* Add a descending track to separate east from up.
* Repeat the sensitivity runs at the troughs where PhysInSAR's depth moves most.

## Related

* [pygeofetch](https://github.com/EOCoreINT/pygeofetch): data access and the Sentinel-1 InSAR chain.
* [pyunwrap](https://github.com/EOCoreINT/pyunwrap): the learned unwrapper (research preview).
* [EGMS](https://egms.land.copernicus.eu/): European Ground Motion Service.

## Licence

No licence yet: all rights reserved until the repository is made public.

Samuel Appiah Kubi · Copernicus Master in Digital Earth, Paris Lodron University Salzburg
