# Predicting stable mineral assemblages with machine learning

Final project, *Machine Learning for Earth and Environmental Sciences* (UNIL, 2026) · Estelle Messerli

Reactive transport codes read the stable mineral assemblage from a precomputed thermodynamic table at every cell
and time step. This project trains four classifiers on that table (linear softmax, polynomial softmax, XGBoost,
support vector machine) to predict the assemblage (10 classes) from Si/Mg and H/Mg in the Si–Mg–H system
(773 K, 1 GPa), and compares them with the table inside a transport simulation.

## Content

| Path | Content |
| --- | --- |
| `data/table_v12.mat` | First lookup table: 500 Si/Mg × 11 H/Mg values (H/Mg up to 10) |
| `data/table_v13.mat` | Extended lookup table: 500 Si/Mg × 38 H/Mg values (H/Mg up to 40, dense below 2.5) |
| `data/test_set.mat` | 20 000 off-grid test compositions with their assemblage |
| `phase_assemblage_ml.ipynb` | All the code: data analysis, k-means, the four classifiers, comparison in the simulation |
| `models/` | The four trained models, exactly as used in the transport simulations |
| `transport_results/` | Outputs of the transport simulations, loaded by the notebook (see below) |
| `figures/` | Figures and tables written by the notebook |

Each table file holds `SiMg` and `HMg` (grid of inputs), `assemblage` (class 1–10), `class_names`, `phases`,
`phase_amounts` and `fluid_SiO2_fraction`. The tables were computed with
[Thermolab](https://github.com/hansjcv/thermolab) (Vrijmoed & Podladchikov, 2022) and the tc-ds55 database
(Holland & Powell, 1998).

## Run

**Locally** (Python ≥ 3.12):

```bash
pip install -r requirements.txt
jupyter notebook phase_assemblage_ml.ipynb
```

**On Google Colab:** open the notebook, set `REPO_URL` in the first code cell to the address of this repository,
and run all cells. The first cell installs the libraries and downloads the repository.

`FULL_SEARCH = True` runs the full hyperparameter search (about 35 min on two cores); `False` uses the retained
hyperparameters only.

## Transport simulations

The 2D reactive transport code belongs to ongoing Master's thesis work in the research group and is not public yet:
it is the only part that cannot be run from this repository. It was run offline with `data/table_v13.mat` and with
the four models in `models/`; only its outputs are provided in `transport_results/`:

- `results.json`: share of cells with the correct assemblage along 10 simulations, and time per part of the loop;
- `hotspot.npz`: final fields of one hot-spot simulation for each method;
- `visited_compositions.npz`: compositions visited by the simulations.

Section 4 of the notebook loads these files and makes the comparison figures.

## Acknowledgements

The code was written with the help of an AI assistant (Claude, Anthropic), with the agreement of the course instructor.

## License

MIT
