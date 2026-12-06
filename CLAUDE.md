# CLAUDE.md

## What this is
ACTSEL (IROS 2024, Kruzliak et al., "Interactive Learning of Physical Object Properties Through Robot Manipulation and Database of Object Measurements"). A Bayesian network over five object properties (Material, Category categorical; Density, Elasticity, Volume continuous as GMM PDFs) is updated by five robot actions (cat-vision, mat-vision, mat-sound, density = weighing, elasticity = squeezing). At each step the action with the highest expected information gain (IG) for the chosen node(s) is executed, without replacement (max 5 steps); optionally it stops when no action has positive expected IG. The paper's results are offline runs over pre-recorded measurements of 17 objects. Pure Python, CPU only, no learning.

## Layout
- `src/network.py`: `ContinuousDistribution`, `Action`, `Node`, `Network` (entropies, expected entropies via emulated updates + BFS message passing, `execute_action`).
- `src/experiments.py`: `ExperimentObject` loads `<BASE>/experiment_<obj>/<action>_<i>/data/measurement.json` (i = 0..4) and pops a random measurement per action.
- `src/main.py`: experiment loop over optimisation modes (Category, Material, Density, Elasticity, Volume, Network-continuous, Network-categorical, Random) x objects x `MAX_ITER` repetitions; writes CSV entropy logs and per-step network JSONs to `data/logs/<timestamp>/<MODE>/`. Hard-coded `BASE_PATH='your/path/to/experiment/data'`.
- `configs/*.json`: actions (confusion matrices, errors), nodes (priors, GMM reference values = paper Tables I-III), transitions. Regenerate from `configs/templates/` with `python3 scripts/templates_to_cfgs.py` (run from repo root).
- Must be run from the repo root (relative `configs/` paths) with `src/` on `sys.path`.

## Data
The measurement tree is not distributed. `docker/fetch_ipalm_data.py` rebuilds it from the public IPALM database REST API (https://cmp.felk.cvut.cz/ipalm/rest/, anonymous, CC-BY 4.0): entries give the processed cat/mat probabilities and elasticity mean/std; raw `joint4_torque` (grams) sensor outputs give the weighing samples. 15/17 objects are available (the two yellow sponges have no ACTSEL entries); 9 elasticity entries with null values are skipped.

## Build / run (Docker)
```
docker build --progress=plain -t osrr/ctu-vras__actsel:demo .
docker run --rm --cpus=3 --name osrr_actsel osrr/ctu-vras__actsel:demo
```
- `docker/run_actsel.py`: executes upstream `src/main.py` with its hard-coded settings replaced from env (`ACTSEL_DATA`, `ACTSEL_MODES`, `ACTSEL_ITERS`, `ACTSEL_TERMINATE`, `ACTSEL_SEED`, `ACTSEL_LOGDIR`).
- `docker/run_demo.sh` (default CMD): Category-optimising ACTSEL vs Random, termination off, 5 repetitions (paper Fig. 7/8), plus Category/Material with termination on (Fig. 6, skip with `ACTSEL_FIG6=0`); then `docker/analyze.py`, which prints mean entropy / cross-entropy per step, action counts per step and `[demo] RESULT: PASS|FAIL` (PASS = ACTSEL has lower Category entropy than Random after step 1 and averaged over steps 1-4; at step 5 both regimes have executed all five actions).
- Python 3.10, numpy 1.26 (code uses `np.trapz`), scipy 1.11, scikit-learn 1.4, pandas 2.1.

## Notes
- `execute_action('density')` assigns `density_node.pdf.val` (typo for `.vals`), so the density posterior itself is not stored; neighbours are still updated by messages. Left as upstream.
- Ground-truth labels for cross-entropy in `docker/analyze.py` are the replicator's own labelling (not in the repo).

## Docker (replication)

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/ctu-vras__actsel:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/ctu-vras__actsel:demo osrr/ctu-vras__actsel:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
