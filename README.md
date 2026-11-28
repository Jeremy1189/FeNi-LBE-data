# Fe–Ni and liquid lead–bismuth interface data

Supporting data for *Early Pb/Bi ingress at Fe–Ni interfaces: temperature sensitivity and the role of matrix composition*. The dataset covers six temperatures from 723 to 1073 K for equiatomic Fe–Ni and four initial Ni atomic fractions from 0.36 to 0.80 at 873 K.

## Download

Download the ZIP assets from [Data release v1.0.0](https://github.com/Jeremy1189/FeNi-LBE-data/releases/tag/v1.0.0). The release contains two figure-data archives, one index and scripts archive, and 13 trajectory archives. Extract them into the **same parent directory**, allowing their `FeNi-LBE-data` folders to merge. The paths below are relative to the merged directory.

| Archive path | Contents |
| --- | --- |
| `figure_01/`, `figure_02/`, `figure_07/` | Manuscript images, initial structures, and archived snapshot frames |
| `figure_03/`–`figure_05/` | Temperature-series normal MSD, opposite-side populations, and conditional Pb/Bi depth |
| `figure_06/` | Archived pair RDF outputs, plotted curves, and first-peak summaries |
| `figure_08/`–`figure_10/` | Composition-series normal MSD, Pb/Bi populations, and conditional depths |
| `figure_11/` | Elemental fraction profiles and the 12 trajectories used to calculate them |
| `table_01_nominal_counts.csv`, `figure_index.csv`, `file_manifest.csv` | Model counts, figure index, and SHA-256 checksums |

## Reproduce the figures

Run from the extracted directory:

```sh
python -m pip install -r requirements.txt
python scripts/verify_plot_data.py
python scripts/plot_figures.py
```

The scripts verify and redraw the eight quantitative figures. The plotted bands show sample standard deviation for Figs. 3–5 and 8–10 and standard error for Fig. 6. Figure 6 can be reproduced from the 72 archived RDF outputs. The available records do not establish the original RDF generation command, frame selection, or slice normalization. Figure 11 pools counts over 0–4.9 ns in 100 bins measured from each box bottom. The archive also identifies the trajectory used to recalculate the duplicate 773 K depth series for Fig. 5.

## Citation and arXiv

For data citation, use the manuscript title and the GitHub release tag `v1.0.0`.

**arXiv preprint:** A link will be added when a public arXiv identifier is available.
