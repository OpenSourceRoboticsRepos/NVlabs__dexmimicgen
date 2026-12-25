# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What it is

Release of the ICRA 2025 paper *DexMimicGen: Automated Data Generation for Bimanual Dexterous
Manipulation via Imitation Learning* (arXiv 2410.24185): nine bimanual robosuite/MuJoCo
environments and links to the generated datasets. The data generation pipeline (paper
Sec. IV), the 60 human source demos, the D1/D2 task variants and policy weights are **not** released.

## Architecture

- `dexmimicgen/environments/` – one file per task; all derive from `TwoArmDexMGEnv`
  (`two_arm_dexmg_env.py`), which rewrites asset paths in stored scene XML
  (`edit_model_xml`). `_check_success()` of each class defines the task success.
  Importing `dexmimicgen` registers them with robosuite.
- `dexmimicgen/models/` – object models and assets. `BlenderObject` writes a temporary
  XML next to its assets, so these folders must be writable.
- `scripts/demo_random_action.py` – random actions in one environment.
- `scripts/download_hf_dataset.py` – whole datasets (60 GB for nine tasks).
- `scripts/playback_datasets.py` – replay by states or `--use-actions`; writes a video.
- `scripts/generate_training_config.py` – BC-RNN configs for robomimic (`dexmimicgen` branch).

Dataset layout: `data/demo_N/{states,actions,datagen_info,obs,action_dict}`, scene XML in the
attribute `model_file`, environment arguments in the attribute `env_args` of `data`.

## Install

robosuite 1.5.1 **from source** (the PyPI wheel lacks `robosuite.examples`, needed by the GR-1
whole-body IK), `mujoco==3.2.6` (replays the released actions bit-exactly; on CPUs with AVX-512 only with the
`OPENBLAS_CORETYPE` and `NPY_DISABLE_CPU_FEATURES` settings of the `Dockerfile`), `mink==0.0.5`,
then `requirements.txt` and `pip install -e .`.

## Docker (replication, CPU only)

- `Dockerfile` – Python 3.10, software rendering (OSMesa), non-root user.
- `docker/fetch_data.py` – copies a fixed random sample of complete demos, without images, by
  HTTP ranges (10 per task by default; `--n 100`: about 1 GB in place of 60 GB).
- `docker/run_demo.py` – default command: state replay, action replay and a scene-mismatch
  baseline; prints `[demo] RESULT: PASS|FAIL` and writes CSV/JSON to `$OUTPUT_DIR`.
- `docker/analyse_segments.py` – groups demos by human source segment.

The commands are in the header of `Dockerfile`.
