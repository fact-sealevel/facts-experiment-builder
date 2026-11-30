# For contributors

This page is for people who want to change `facts-experiment-builder` (FEB) itself: fix a bug, add a feature, or support a new kind of module. It gives a high-level picture of what the package does, the core data structures it is built around, and the two main command flows, `setup-experiment` and `generate-*`.

It shows the overall shape, not every function. Once you know which part you need, the docstrings in the source fill in the details. If you run into problems or questions, don't hesitate to raise an issue or reach out to [emarshall@impactlab.org](emarshall@impactlab.org). 

> **Other contributor pages**
> - Adding a **module** to the ecosystem (writing its module YAML): see the [module contributor documentation](https://github.com/fact-sealevel/facts-module-registry/blob/main/module_contributor_documentation.md) in `facts-module-registry`.
> - Packaging a module's **input data**: see [Packaging input data for a new module](CONTRIBUTING_MODULE_DATA.md).

---

## What FEB does

FACTS2 modules are containerized command-line applications. Each one projects a component of sea-level change, such as thermal expansion or an ice sheet. FEB doesn't run any science itself. Its job is to turn a user's description of an experiment into a file that runs the right containers, with the right arguments, in the right order.

It does that in two stages, each with its own CLI command:

| Stage | Command | Reads | Writes |
|---|---|---|---|
| **Set up** | `feb setup-experiment` | CLI options and the module YAMLs in [`facts-module-registry`](TODO-facts-module-registry-url) | `experiment-config.yaml`, which the user then completes by hand |
| **Generate** | `feb generate-compose` / `feb generate-apptainer` | The completed `experiment-config.yaml` | A Docker Compose file or an Apptainer bash script |

Two design points shape the whole codebase:

- **Module YAMLs drive everything.** FEB has no hard-coded knowledge of individual modules. What a module needs (arguments, input files, outputs, volume mounts) comes from its `*_module.yaml` in the [facts-module-registry](TODO-facts-module-registry-url).
- **`experiment-config.yaml` is self-contained.** At setup time, each module's schema is copied ("frozen") into the config under `module_schemas`. `generate-*` reads schemas from there, not from the registry, so a config keeps working even if the registry changes later.

### Package layout

The code is split into four layers. `core` imports nothing from the other three, so the domain logic can be tested without touching disk. `application` reaches storage mainly through *ports* (interfaces), which `io` adapters implement, though a few helpers in `io` (e.g. `io/paths.py`) are still imported directly.

| Layer | Path | Responsibility |
|---|---|---|
| `cli` | `src/facts_experiment_builder/cli/` | Click commands, prompts, console output. No business logic. |
| `application` | `src/facts_experiment_builder/application/` | Orchestrates each command and defines the *ports* (interfaces) it needs, e.g. `ModuleRegistry` and `ExperimentRepository` in `application/storage.py`. |
| `core` | `src/facts_experiment_builder/core/` | Domain objects and pure logic: module schemas, experiments, steps, workflows, path resolution. No file I/O. |
| `io` | `src/facts_experiment_builder/io/` | *Adapters* that touch the filesystem: reading the registry, reading and writing `experiment-config.yaml`, rendering run files. |

---

## Core structures

### `ModuleSchema`: a module YAML in memory

`core/module/module_schema.py`

Every `*_module.yaml` in `facts-module-registry` loads into a `ModuleSchema`, through `ModuleSchema.from_dict()`. It holds:

- top-level module facts: `module_name`, `container_image`, `command`, `uses_climate_file`, `volumes`, `depends_on`, `per_workflow`, `output_types`
- `arguments`, an `ArgumentsSpec` (see below) describing every CLI argument the container accepts
- `extra`, which holds any top-level YAML keys not listed above, such as `input_dir_name`

It also has helper methods that other code uses to ask questions about a module, for example `get_output_volume_input_keys()` (which inputs come from another module's outputs) and `get_climate_output_type()` (which climate output a sea-level module consumes).

`ModuleSchema.to_dict()` reverses `from_dict()`. That is how the schema gets frozen into `experiment-config.yaml` at setup time and read back by `generate-*`.

Where schemas come from depends on the command:
- **`setup-experiment`** reads them from the registry through the `ModuleRegistry` port. The filesystem adapter is `FileSystemModuleRegistry` in `io/module_registry.py`.
- **`generate-*`** reads them from the `module_schemas` section of `experiment-config.yaml`.

### ArgSpecs: the fields of a module YAML

`core/module/arg_specs.py`

The `arguments:` block of a module YAML is checked by Pydantic models, one per section:

```
ArgumentsSpec
├── top_level:          list[TopLevelArgSpec]       experiment-wide params (scenario, nsamps, ...)
├── options:            list[OptionArgSpec]         module-specific settings (seed, chunksize, ...)
├── inputs:             list[InputArgSpec]          input files/dirs
├── fingerprint_params: list[FingerprintParamSpec]  fingerprint data
└── outputs:            OutputsSpec
    ├── files:          list[OutputFileSpec]        output files (with output_type, pass_to_total)
    └── other:          list[OtherOutputSpec]
```

All of them extend `BaseArgSpec`, which has the fields every argument shares: `name` (the CLI flag), `type`, `source`, `help`, `optional`, and `mount` (a `MountSpec`: which volume and container path the value lives under). Each subclass adds only the fields relevant to its section, for example `filename`/`filename_map` on inputs or `output_type`/`pass_to_total` on output files.

Things to know:
- **Unknown fields are rejected.** Every model uses `extra="forbid"`. A typo in a module YAML fails at load time, not silently at generate time. **To add a new module-YAML field, you add it to the right ArgSpec class.**
- **`source:` is parsed into a `SourcePath`** (`core/module/source_path.py`). This dotted string says where the argument's value comes from at generate time. `metadata.<param>` reads a top-level experiment param. `module_inputs.<section>.<key>` reads the module's own section of `experiment-config.yaml`, or one of its resolved paths.

### Other structures, by command

The tables below group the other core structures by the command that uses them, matching the two sequences further down. The **Scale** column gives the level of the experiment each structure describes, from largest to smallest:

- **experiment**: the whole experiment
- **step**: one experiment step (climate, sea-level, totaling, extreme sea-level)
- **module**: one module in the experiment
- **service**: one container run in the generated run file. Climate and sea-level modules run as one service each. facts-total and ESL run as one service per workflow (and, for facts-total, per output type), so a single module can become several services.

#### Used by both `setup-experiment` and `generate-*`

| Structure | Scale | Where | What it is |
|---|---|---|---|
| `ModuleSchema` | module | `core/module/module_schema.py` | A module YAML in memory (see [above](#moduleschema-a-module-yaml-in-memory)). Setup loads it from the registry. Generate loads it from the config's `module_schemas` section. |
| `FactsExperiment` | experiment | `core/experiment/experiment.py` | A complete experiment: top-level params, paths, workflows, and four **steps**. Setup builds it from an `ExperimentSkeleton`. Generate rebuilds it from a `LoadedExperimentConfig` (`FactsExperiment.from_loaded_config()`), mainly to read which modules are in which step. |
| Steps: `ClimateStep`, `SealevelStep`, `TotalingStep`, `ExtremeSealevelStep` | step | `core/steps/` | One per experiment step. Each holds the `ModuleExperimentSpec`(s) for the module(s) in that step, or the user-supplied data that replaces them. |
| `ModuleExperimentSpec` | module | `core/module/module_experiment_spec.py` | One module's section of `experiment-config.yaml`: its `inputs`, `options`, `fingerprint_params`, `outputs` and `image`. Setup pre-fills it from the `ModuleSchema` with defaults and placeholders for the user to complete. Generate reads it back from the config (`from_dict()`). |

#### `setup-experiment` only

| Structure | Scale | Where | What it is |
|---|---|---|---|
| `ExperimentSkeleton` | experiment | `core/experiment/skeleton.py` | What the user asked for on the command line: module names or supplied data for each step, plus workflows. No schemas loaded yet. |
| `ExperimentConfig` | experiment | `core/experiment/experiment_config.py` | The exact shape written to `experiment-config.yaml`. Built from a `FactsExperiment` by `facts_experiment_to_config()`. |

#### `generate-*` only

| Structure | Scale | Where | What it is |
|---|---|---|---|
| `LoadedExperimentConfig` | experiment | `core/experiment/loaded_config.py` | Typed, validated view of an `experiment-config.yaml` read back from disk. This is where `generate-*` starts. |
| `ModuleServiceSpec` | service | `core/module/module_service_spec.py` | A `ModuleSchema` plus this experiment's values and resolved host paths (`ModuleServiceSpecComponents`). It builds the CLI args, volume binds, and env vars for one service. |
| `ServiceRun` | service | `core/module/service_run.py` | Everything needed to run one service (image, args, binds, env, output dir), **independent of backend**. Produced by `ModuleServiceSpec.to_service_run()`. |
| `ServiceNode` | service | `application/execution_graph.py` | One service in the graph: its `ServiceRun`, its `Stage`, the services it depends on, and any files it must wait for. |
| `ExecutionGraph` | experiment | `application/execution_graph.py` | Every `ServiceNode` in the experiment, in run order. Every backend reads this same graph. |
| `ExecutionBackend` | experiment | `application/backend.py` | Port (protocol) for turning an `ExecutionGraph` into the experiment's run file: `render()` and `write()`. Adapters: `ComposeBackend`, `ApptainerBackend` in `io/`. |

---

## The `setup-experiment` sequence

**CLI options → `experiment-config.yaml`**

```
cli/setup_experiment_cli.py  main()
│
├─ application/setup_experiment.py  prepare_experiment_setup()
│     ├─ ExperimentName + ExperimentPaths      check the experiment doesn't already exist
│     └─ ExperimentSkeleton.from_inputs()      step choices from CLI options
│
├─ cli/workflow_prompts.py  _resolve_workflows()   ask the user to define workflows
│
└─ application/setup_experiment.py  finalize_experiment_setup()
      ├─ ModuleRegistry.get_schema()  ──► ModuleSchema per module       (from the registry)
      ├─ TopLevelParams                       experiment-wide params from CLI options
      ├─ experiment_skeleton_to_facts_experiment()
      │     └─ hydrate_experiment()           build each step from its schema(s)
      │           └─ ModuleExperimentSpec.from_module_schema()   one per module
      │     ──► FactsExperiment
      └─ ExperimentRepository.add()           (io/experiment_repository.py)
            ├─ facts_experiment_to_config()  ──► ExperimentConfig
            └─ write_config_jinja2()         ──► experiment-config.yaml
```

The key point is the change in what each object knows. `ExperimentSkeleton` has only names. Once schemas are loaded, the skeleton is *hydrated* into a `FactsExperiment`, whose steps hold one `ModuleExperimentSpec` per module. That experiment is then flattened into an `ExperimentConfig` and written to disk. The frozen `ModuleSchema` of each module travels with its `ModuleExperimentSpec` and is written to the config's `module_schemas` section.

The `ModuleExperimentSpec` sections are intentionally incomplete: some values are placeholders that the user fills in before running `generate-*`.

---

## The `generate-*` sequence

**`experiment-config.yaml` → run file**

> This section describes the structure on the `reorg_b_option2_preview` branch, where `generate-compose` and `generate-apptainer` share one pipeline and differ only in the backend they pass in.

```
cli/generate_compose_cli.py    main()  ── passes ComposeBackend()
cli/generate_apptainer_cli.py  main()  ── passes ApptainerBackend()
│
└─ application/generate_run_file.py  generate_run_file(backend=...)
      ├─ ExperimentRepository.get()  ──► LoadedExperimentConfig
      ├─ resolve_experiment_data_paths()  ──► ExperimentDataPaths   (host input/output roots)
      │
      ├─ application/prepare_plan.py  prepare_execution_plan()
      │     ├─ ModuleSchema.from_dict()  per module      (from config's module_schemas)
      │     ├─ FactsExperiment.from_loaded_config()      which modules are in which step
      │     ├─ build_module_service_spec()  ──► ModuleServiceSpec per climate / sea-level module
      │     └─ per-workflow facts-total and ESL ModuleServiceSpecs
      │     ──► _ExecutionPlan
      │
      ├─ application/execution_graph.py  build_execution_graph()
      │     └─ ModuleServiceSpec.to_service_run()  ──► ServiceRun per service
      │     ──► ExecutionGraph  (ServiceNodes with Stage + depends_on + wait_for_files)
      │
      ├─ backend.render(graph, RunInfo)   backend-specific formatting
      └─ backend.write(content, path)     ──► experiment-compose.yaml / Apptainer script
```

The sequence moves from backend-neutral to backend-specific:

1. **Plan** (`prepare_execution_plan`): one `ModuleServiceSpec` per service. Climate and sea-level modules get one each. facts-total gets one per workflow × output type, and ESL one per module × workflow.
2. **Graph** (`build_execution_graph`): each spec becomes a `ServiceRun` inside a `ServiceNode`, tagged with a `Stage`: `INDEPENDENT`, `NEEDS_CLIMATE`, `TOTALING`, or `EXTREME_SEALEVEL`.
3. **Render** (`ExecutionBackend`): only here does output format matter. `ComposeBackend` turns each node's `depends_on` into Compose dependencies. `ApptainerBackend` groups nodes by `Stage` into the script's sequential stages and uses `wait_for_files` for climate outputs.

**To add a new way of running experiments**, write a new `ExecutionBackend` adapter. Everything up to the graph is shared.

---

## Where to make common changes

| If you want to... | Start in |
|---|---|
| Support a new field in module YAMLs | `core/module/arg_specs.py`, then wherever the field is read (`ModuleServiceSpec` for runtime behavior, `ModuleExperimentSpec` for what appears in the config) |
| Change what `experiment-config.yaml` looks like | `ModuleExperimentSpec`, `core/experiment/experiment_config.py`, `io/write_config.py`, plus `LoadedExperimentConfig` so it can still be read back |
| Change how a service's args, mounts or env are built | `core/module/module_service_spec.py` |
| Change service ordering or dependencies | `application/execution_graph.py` |
| Change Compose or Apptainer output formatting | `io/compose_backend.py` / `io/compose_service.py`, or `io/apptainer_backend.py` / `io/apptainer_service.py` / `io/write_apptainer.py` |
| Add a CLI option | the command in `cli/`, then thread it through the matching `application/` function |
