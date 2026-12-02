# Graded Nociceptive Stimulation Across S1, PFC and ACC

Nickolaj Ajay Atchuthan, Christian Kruse Pedersen, Winnie Jensen and Suzan Meijs · Center for Neuroplasticity and Pain, Aalborg University

IASP 2026 World Congress on Pain, Bangkok (Poster 105, abstract 10418) · [Interactive page](https://nicaja.github.io/IASP-2026-Graded-Nociceptive-Stimulation/) · [Poster (PDF)](docs/poster.pdf) · [PhD project](https://vbn.aau.dk/en/projects/p%C3%A5-overfladen-og-i-dybden-karakterisering-og-afkodning-af-kortika/)

[![Each animal's waveforms at 2× and 20× motor threshold and its change in total, evoked and induced power](docs/figures/each-animal.gif)](https://nicaja.github.io/IASP-2026-Graded-Nociceptive-Stimulation/)

*Each animal's waveforms at 2× and 20× motor threshold (MT) alongside its total, evoked and induced power ratios.*

This repository contains the analysis code, summary results and interactive figures for Poster 105 at IASP 2026 and the accompanying manuscript (in preparation).

## Overview

We recorded simultaneously from primary somatosensory cortex (S1), prefrontal cortex (PFC) and anterior cingulate cortex (ACC) in 18 anaesthetised pigs while stimulating the ulnar nerve at 2×, 10× and 20× MT.

- Evoked (phase-locked) power was higher at 10× and 20× than at 2× MT in all three regions (1.25× in S1 and PFC, and 1.75× in ACC at 20× MT).
- No broad total- or induced-power contrast survived Holm correction.
- Corrected time–frequency maps showed localised total-power differences in S1 and ACC within ~160 ms of stimulation.

Separating phase-locked and non-phase-locked components revealed intensity effects that a broad power average missed.

![Total, evoked and induced power ratios for every region and contrast](docs/figures/poster-fig3-power-components.svg)

*Poster Fig. 3: power ratios with 95% confidence intervals (circles: total, squares: evoked, triangles: induced; filled markers with asterisks survive Holm correction).*

## Repository layout

| Path | Contents |
|---|---|
| `config.toml` | Analysis parameters |
| `src/gradedstim/` | Power features, mixed models, time–frequency maps, aperiodic fits, figures and tables |
| `results/` | Numbers behind all figures and tables ([guide](results/README.md)) |
| `docs/` | Interactive page, poster PDF and figures |
| `preprocessing/` | Scripts used to build cleaned epochs from BIDS recordings |

## Running the code

```sh
pip install -e .          # or: uv sync (exact environment in uv.lock)
python -m gradedstim figures                     # rebuild article figures from results/
python -m gradedstim page                        # rebuild interactive page data and GIF
python -m gradedstim features --epochs <folder>  # ~30 min on 6 cores
python -m gradedstim statistics                  # ~10 min
```

Built on Python 3.12 with pinned versions in `pyproject.toml`. A clean rerun matched every Holm decision, corrected map and supplementary table reported in the manuscript ([verification notes](results/README.md#checks-against-the-reported-run)).

## Data and license

The BIDS recordings are being prepared for a separate dataset release and are available on reasonable request ([atchuthan.com](https://atchuthan.com)). Code is released under the MIT licence.
