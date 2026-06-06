# optimalquota

MATLAB implementation of seat-allocation (apportionment) methods for
**party-list proportional representation**, with a case study on the
**2019 Thai general election**. The code reproduces the analysis in:

> Nongnual, T. (2020). *An Allocation Method Using Quota Optimization
> for the Election of Party-List Proportional Representatives with
> Equal Votes Per Seat.* **Burapha Science Journal**, 25(2), 578–594.

The paper proposes a **quota-optimisation** allocation method designed
to keep the number of votes per seat as equal as possible across
parties, and compares it against the classical divisor methods.

## Methods implemented

| # | Method | Divisor sequence |
|---|---|---|
| 1 | D'Hondt (Jefferson) | 1, 2, 3, 4, … |
| 2 | Webster / Sainte-Laguë | 1, 3, 5, 7, … |
| 3 | Modified Sainte-Laguë | 1.4, 3, 5, 7, … |
| 4 | Imperiali | 2, 3, 4, 5, … |
| 5 | Huntington–Hill | √(i·(i+1)) |
| 6 | Largest-remainder (Hare/Droop quota) | — |
| 7 | **Quota-optimisation (this work)** | optimised per election |

Each method is implemented as a self-contained block in
[`alloelec.m`](alloelec.m); the helper [`alloelecanalyze.m`](alloelecanalyze.m)
aggregates results across runs.

## Data

- [`edatatab.mat`](edatatab.mat) — raw party-vote table from the
  **2019 Thai general election** (150 party-list seats).
- [`output10000.mat`](output10000.mat) — pre-computed results from
  10 000 Monte-Carlo simulated elections used in the paper for
  statistical comparison of the methods.

## How to run

Open MATLAB (R2018b or later recommended) in this folder, then:

```matlab
% Pick ONE input mode at the top of alloelec.m:
%   rawdat = 1; simmu = 0;   % use the real 2019 dataset
%   rawdat = 0; simmu = 1;   % run 10 000 random elections

alloelec            % runs all seven allocation methods
alloelecanalyze     % aggregates and compares the outputs
```

The script prints the seat distribution from each method and stores the
per-method results in `represultstab` for further analysis.

## Requirements

- MATLAB R2018b or newer (no toolboxes required for the core code).

## License

Released under a **non-commercial use license** — free to use, study,
modify, and redistribute for academic, educational, or any other
non-commercial purpose. Commercial use requires written permission from
the author. See [`LICENSE`](LICENSE) for the full terms.

## How to cite

If you use this code, please cite the associated paper:

> Nongnual, T. (2020). An Allocation Method Using Quota Optimization
> for the Election of Party-List Proportional Representatives with
> Equal Votes Per Seat. *Burapha Science Journal*, 25(2), 578–594.

BibTeX:

```bibtex
@article{nongnual_optimalquota_2020,
  author  = {Nongnual, Teeranan},
  title   = {An Allocation Method Using Quota Optimization for the
             Election of Party-List Proportional Representatives with
             Equal Votes Per Seat},
  journal = {Burapha Science Journal},
  volume  = {25},
  number  = {2},
  pages   = {578--594},
  year    = {2020}
}

@software{nongnual_optimalquota_software,
  author       = {Nongnual, Teeranan},
  title        = {optimalquota: MATLAB implementation of quota-optimised
                  seat allocation},
  year         = {2020},
  institution  = {Department of Chemistry, Faculty of Science,
                  Burapha University, Thailand},
  url          = {https://github.com/teeranann/optimalquota}
}
```

## Acknowledgements

This work was developed with support from a research grant by
**Burapha University (BUU)** and **Thailand Science Research and
Innovation (TSRI)**.
