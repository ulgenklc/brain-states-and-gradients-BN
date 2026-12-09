# Brain states and cortical gradients in bulimia nervosa: tutorial notebooks

Two stand-alone Jupyter notebooks that walk through the analysis pipeline used in our study of bulimia nervosa (BN) and healthy controls (HC) scanned in two metabolic states (Fasted and Fed):

1. `brain_states.ipynb` clusters fMRI frames into recurring brain states with k-medoids, computes state metrics for every scan, and compares them between groups and sessions.
2. `cortical_gradients.ipynb` builds functional connectivity gradients, aligns them across scans, and asks how brain states, networks and the gradient axes differ between groups and sessions.

Both notebooks run on simulated data, so they work out of the box and contain no participant data. The simulated brain data carry no built-in group or session effect, which means the group and session results are expected to be null apart from chance. The notebooks are a working template for the methods, not a reproduction of the findings in the paper.

## Repository contents

| File | What it is |
|---|---|
| `brain_states.ipynb` | Brain-state (k-medoids) tutorial |
| `cortical_gradients.ipynb` | Cortical gradient tutorial |
| `brain_states_K5.pickle` | State means saved by `brain_states.ipynb` and read by `cortical_gradients.ipynb` |
| `README.md` | This file |

## What each notebook covers

### Brain states (`brain_states.ipynb`)

- Simulated data: 30 BN and 30 HC participants, each scanned Fasted and Fed, 85 regions in 7 networks, 400 volumes per scan at a TR of 1.2 s.
- Clustering of all frames into K brain states with k-medoids (correlation distance, k-medoids++ start, the restart with the lowest inertia is kept).
- State metrics per scan: fractional occupancy, mean dwell time, appearance rate per minute, transition probabilities between states and persistence probabilities.
- Group and session comparisons with linear mixed models (`metric ~ Session * Group + Age + BMI`, random intercept per subject), with group, session and interaction contrasts, Cohen's d, FDR across states, and estimated marginal means.
- Transition profiles out of one state (repeated-measures ANOVA with post hoc tests).
- Associations with clinical scores (robust regression for continuous scores, negative binomial regression for counts).
- At the end, the state means for K = 5 are saved to `brain_states_K5.pickle` for the gradient notebook.

### Cortical gradients (`cortical_gradients.ipynb`)

- Simulated data for the same 60 participants and clinical table: 1000 cortical regions placed along one continuous cortical axis, so the data have a clear principal gradient. The axis is cut into 7 stretches labelled VIS, SOM, DAT, VAT, LIM, FPN and DMN; these names are only labels.
- Connectivity gradients with diffusion map embedding (BrainSpace, cosine kernel, top 10% of connections per region, 3 components), computed from a reference built from all scans, with each scan aligned to it by Procrustes rotation.
- Variance explained by each gradient.
- Separation of two brain states in gradient space: each state's centroid is its activation pattern used as weights on the regions' gradient positions.
- Range and variance of each gradient per scan.
- Dispersion of each network along the gradients.
- Group and session comparisons with the same mixed-model contrasts and estimated marginal means as the brain-state notebook.

## Getting started

Install the packages:

```bash
pip install numpy pandas scipy matplotlib seaborn statsmodels patsy pingouin scikit-learn-extra brainspace
```

`scikit-learn-extra` is only needed for real k-medoids clustering, and `brainspace` only for real gradients (it also installs `vtk`, a large download). The notebooks were last run with Python 3.13, numpy 2.5, pandas 3.0, scipy 1.18, matplotlib 3.11, seaborn 0.13, statsmodels 0.15.0, pingouin 0.7.0, scikit-learn-extra 0.3.1 and brainspace 0.3.0.

Run `brain_states.ipynb` first, then `cortical_gradients.ipynb`. The gradient notebook reads `brain_states_K5.pickle`, which is included in the repository, so it can also be run on its own.

### Quick mode and full mode

Both notebooks run in seconds by default:

- `RUN_KMEDOIDS = False` places 5 random medoids and assigns each frame to the nearest one. Set it to `True` for real k-medoids (K = 3 to 6). This builds a frames-by-frames distance matrix: at the default 48,000 frames that is about 18 GB of memory, so lower `n_tp` (for example to 100) on a laptop.
- `RUN_GRADIENTS = False` uses randomly generated gradients shaped like the real output. Set it to `True` to compute real gradients with BrainSpace (about 20 s). The random gradients are not derived from the data, so their values are not comparable with those of a real run.

## Adapting the notebooks to your own data

The simulation cells build the same objects that the analysis cells expect, so you can replace them with your own data and keep the rest of the notebook.

Brain-state notebook:

- `fMRI_fasted`, `fMRI_fed`: dictionaries mapping each participant ID (a string) to a regions x timepoints array.
- `fMRIID_fasted`, `fMRIID_fed`: sorted lists of the IDs scanned in each session.
- `bnID`, `healthyID`: lists of IDs in each group.
- `clinical`: one row per participant with `masterid`, `group`, `age`, `bmi` and your clinical measures; list the measures in `clinical_measures`, and put count measures in `nb_measures`.
- TR: `dwell_times` converts frames to seconds with a 1.2 s TR, and `appearance_rate` uses 50-frame windows (1 minute at 1.2 s). Change both if your TR differs.
- K: choose the number of states from your own k-medoids run (inertia, silhouette); the notebooks use K = 5.

Gradient notebook:

- `fMRI_all`: dictionary mapping (ID, session) to a regions x timepoints array in your gradient parcellation (for example Schaefer 1000).
- `subjectIDs`: dictionary mapping each session to the list of IDs scanned in it.
- `net_names` and `roi_net`: the network label of each region (for example Yeo 7 networks).
- `brain_states_K5.pickle`: use your own states from the k-medoids run on the same data.
- Mapping brain states onto the gradient parcellation: the tutorial gives each of the 85 state regions a block of neighbouring parcels from the same network. With real data, use a hierarchical parcellation, or the overlap between the two atlases, to map the state regions onto the gradient parcels.
- Gradient settings (`sparse`, `kernel`, `approach`, `num_grad`) and the reference (`'all'`) are set in the gradient cell.

Statistical notes:

- Group and session effects use linear mixed models with a random intercept per subject. With few repeated measures the subject variance is sometimes estimated at zero; the models still fit, and Cohen's d then uses the residual SD alone.
- Group contrasts are BN minus HC and session contrasts are Fed minus Fasted in both notebooks.
- Clinical scores are measured once per participant, so clinical associations use one row per participant (state metrics averaged over sessions, or one session at a time), not both sessions as separate rows.
- `brain_states_K5.pickle` is a Python pickle. Only load pickle files you trust, because loading one can run code.

## Citation

If you use these notebooks, please cite:

> [Author list]. Metabolic state aberrantly shapes brain-state dynamics and cortical gradient organization in bulimia nervosa. [Journal, year, DOI].

The gradient analysis uses BrainSpace:

> Vos de Wael R, et al. BrainSpace: a toolbox for the analysis of macroscale gradients in neuroimaging and connectomics datasets. Communications Biology (2020).

## License

[Choose a license, for example MIT, and add it as a `LICENSE` file.]

## Contact

Bengier Ülgen Kılıç, Icahn School of Medicine at Mount Sinai. https://ulgenklc.github.io
