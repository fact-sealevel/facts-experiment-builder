# Setup Guide

This page contains instructions for getting started working with FACTS2. Configuring and running a FACTS2 experiment involves specifying modules to include in your experiment. This page includes instructions on initializing a workspace, downloading input data required to run different modules, and accessing the module registry.

 🚧 THIS PAGE IS UNDER CONSTRUCTION 🚧  
 Check back soon for updates.

## Workflow at a glance

1. **`feb init`** — initialize your workspace (creates `experiments/`, clones module registry)
2. **Download input data** — see section ii below
3. **`feb check-data`** — verify that all expected input files are present before running
4. **`feb setup-experiment`** — configure an experiment and write `experiment-config.yaml`
5. **`feb generate-compose`** — generate the Docker Compose run script
6. **`docker compose ... up`** — run the experiment

---

## i. Initialize your workspace

Navigate to the directory where you will store FACTS2 experiments (e.g. `/Users/Desktop/projects/facts2_work`).

Run `feb init` to set up your project workspace:

```shell
uvx --from git+https://github.com/fact-sealevel/facts-experiment-builder@main feb init
```

This single command:
1. Creates an `experiments/` subdirectory to hold all files and outputs associated with your experiments
2. Clones the [facts-module-registry](https://github.com/fact-sealevel/facts-module-registry) into your workspace
3. Adds `facts-module-registry/` and `apptainer_sif_files/` (where `generate-apptainer` scripts store Apptainer images; it's created when you first run one) to the workspace's `.gitignore`, creating the file if needed
4. Writes a `.facts-workspace` marker file

It is safe to re-run on an already-initialized workspace — existing directories and files will not be overwritten.

After running `feb init`, your workspace should look like this:

```
my-facts-workspace/
├── .facts-workspace                  # marker file written by feb init
├── experiments/                      # your experiment directories will go here
└── facts-module-registry/            # cloned from GitHub
    ├── fair-temperature/
    │   └── fair_temperature_module.yaml
    ├── bamber19-icesheets/
    │   └── bamber19_icesheets_module.yaml
    └── ... (one directory per module)
```

For more detail on the `experiments/` directory, head [here](EXPERIMENTS.md).

---

## ii. Downloading module input data

This section describes how to download and organize input data for modules in the FACTS 2 ecosystem for use with `facts-experiment-builder`.

Input data can be stored anywhere on your machine — it does not need to live inside your workspace. The download commands assume a standard layout with a `data/` directory inside your workspace root. If your data is stored elsewhere, adjust the paths accordingly and pass the correct paths to `feb setup-experiment` via `--module-specific-input-data` and `--shared-input-data`.

For detailed instructions of how to download module input data and copy-paste examples you can use to download and organize the data, see the **[Module input data overview](https://fact-sealevel.github.io/getting_started/downloading_input_data/)** in the main FACTS documentation. Each module has its own section there, named after its `module_name`.

---

## iii. Verifying your data with `feb check-data`

After downloading input data, run `feb check-data` from your workspace root to verify that all expected files are present before setting up an experiment:

```shell
feb check-data --data-dir data
```

By default, this scans `data/module_specific_input_data/` for any module directories you have downloaded, checks that every expected input file is present according to the module registry, and also checks `data/shared_input_data/`. It reports a ✓ or ✗ per module, lists any missing files by path, and flags any subdirectories that don't correspond to a known module. 

If `--data-dir` is not specified it defaults to `./data`. Pass alternative paths for `--module-specific-input-data` and `--shared-input-data` if your data is not stored in the standard layout.

Example output:

```
- - - - - - - - -  Checking FACTS data directory  - - - - - - - - -
Module-specific inputs: data/module_specific_input_data
Shared inputs:          data/shared_input_data

✓ fair-temperature (4/4 files present)
✗ bamber19-icesheets (0/1 files present)
  missing: data/module_specific_input_data/bamber19-icesheets/bamber19_icesheets_preprocess_data.tgz

Shared input data:
✓ shared_input_data (3/3 files present)

To download missing files, see the module input data page on the FACTS docs site:
https://fact-sealevel.github.io/getting_started/downloading_input_data/
To see exactly which filenames a module expects, check the module's YAML in
facts-module-registry.

- - - - - - - - -  1 module(s) have missing files  - - - - - - - - -

3 module(s) checked — 2 complete, 1 with missing files
```

Once all modules that you plan to run show ✓, you are ready to create experiments. Head to the facts-experiment-builder [README](../README.md#create-an-experiment) for an example of how to create a new experiment with `feb setup-experiment`.
