# Brainlife.io MNE Apps - Instructions

This is the single source of conventions for every app in this repo. The agents in
`.claude/agents/` enforce or apply these rules and link back to the sections here rather than
restating them; when a rule changes, change it here only.

## Project Overview

This is a collection of Brainlife.io applications for neuroimaging data processing, specifically focused on MEG/EEG data analysis using the MNE-Python library. Each folder contains a separate app with a standardized structure for processing neuroimaging data through containerized Python scripts.

## Project Structure

### App Organization
- Each folder contains a complete Brainlife.io application
- Apps follow a consistent pattern for neuroimaging data processing workflows
- Apps are designed to run in Docker/Singularity containers via the Brainlife.io platform

### Standard App Components

Every app typically contains:

1. **`main`** - Bash script that:
   - Sets up PBS/SLURM job parameters
   - Executes the Python script via Singularity container (image: see "Docker images" below)
   - The Python entrypoint invoked must be named exactly `main.py` — no alternate entrypoint filenames are permitted

2. **`main.py`** - Main Python script that:
   - No ad-hoc definitions for "main" or "generate-report" or "apply_filter" functions, but rather a single main.py that handles all processing steps for the app
   - Loads configuration from `config.json`
   - Ensures only the output directories the app actually writes to exist — typically some subset of `out_dir`, `out_figs`, `out_report`. Do not create unused output directories
   - Processes neuroimaging data using MNE-Python
   - Saves outputs to designated directories
   - Generates reports and visualizations as needed
   - Creates `product.json` for Brainlife.io interface as needed

3. **`config.json`** - Configuration file containing example:
   - Input file paths
   - Processing parameters such as
    - Channel selections
    - Filter settings
    - Event mappings
   - No comment fields
   - Required for every app that exposes user-configurable parameters; apps with no parameters may omit it, but must still call `load_config()` with sane defaults
   - A `config.json.example` alone is never sufficient — if example values are meant to be used for testing, `config.json` itself must also exist

4. **`README.md`** - Must follow the "App README policy" section below.

5. **`brainlife_utils/`** - Shared utility library containing:
   - must be a real git submodule: git submodule add git@github.com:BrainlifeMEEG/brainlifeMEEG_utils.git brainlife_utils. A plain copied `brainlife_utils/` directory (no `.git`) is non-compliant — it cannot receive upstream fixes and will drift
   - Configuration handling (`config_utils.py`)
   - File operations (`file_utils.py`)
   - Data processing helpers (`data_utils.py`)
   - Report generation (`report_utils.py`)
   - Plotting utilities (`plot_utils.py`)
   - No local helper/utility module of any name (`helper.py`, `brainlife_apps_helper/`, or similar) is permitted. All shared logic must live in `brainlife_utils`; if a helper contains logic not yet in `brainlife_utils`, upstream it there first, then remove the local copy.

## Common Patterns

### Data Flow
1. Input: EEG/MEG data files: always `.fif` except for conversion apps (e.g. egi2mne)
2. Processing: MNE-Python analysis functions
3. Output: Processed data files, reports, and visualizations

### Container Usage
- Apps use the images listed under "Docker images" below.
- Executed via Singularity for HPC compatibility

### Output Structure
- `out_dir/` - Primary data outputs (e.g., `raw.fif`, `meg-epo.fif`; see "Output file naming conventions")
- `out_figs/` - PNG plots and visualizations
- `out_report/` - HTML reports (MNE Report html)
- `product.json` - Metadata for Brainlife.io interface

### Configuration Handling
- JSON configurations with parameter validation
- `brainlife_utils.config_utils` provides None-value conversion for config parameters

## Docker images

Use the lean `brainlifemeeg/*` images; the older `brainlife/mne:*`, `brainlife/mne-freesurfer:*` and
third-party personal images are being phased out.

| Image | Use for |
|---|---|
| `docker://brainlifemeeg/mne:1.12.1` | Default for every app that only needs MNE-Python |
| `docker://brainlifemeeg/mne-freesurfer:1.12.1-7.4.1` | Apps that call FreeSurfer binaries or need Qt/pyvista offscreen 3D rendering (coreg, forward, source-estimate, label-timecourse, make-bem, source-space) |
| `docker://brainlifemeeg/mne-freesurfer:1.12.1-7.4.1-r1` | Same image plus `fsafd/`, required by `recon-all -all` (app-freesurfer-MEEG) |
| `docker://brainlifemeeg/mne-fsaverage:1.12.1` | Apps that need the `fsaverage` template subject baked in (gedai, gedai-epo) |

Image sources live in `docker-mne/`, `docker-mne-freesurfer/` and `docker-mne-fsaverage/`; read
the README there before adding or bumping an image. Extra Python packages not in the image are
`pip install --user`-ed at run time from `main` (meegflow-app and gedai pattern), not baked into a new image.

## App Categories

### Data Conversion Apps (`*2mne`)
- Convert various formats to MNE-compatible `.fif` files
- Examples: `bdf2mne`, `edf2mne`, `ctf2mne`

### Preprocessing Apps (`filter-*`, `*-filter`)
- Apply temporal filters
- Examples: `filter-raw`, `filter-epo`, `filter-chpi`

### Projector computation for artifact removal (`ICA-*`, `SSP-*`)
- Independent Component Analysis and Signal Space Projection
- Examples: `ICA-fit`, `ICA-apply`, `SSP-projectors-ECG`

### Denoising (`gedai*`)
- Examples: `gedai`, `gedai-epo`

### Epoching and Events (`epoch*`, `events*`)
- Event detection and epoch extraction
- Examples: `epoch`, `events`

### Analysis Apps (`psd`, `peak-*`)
- Spectral analysis and feature extraction
- Examples: `psd`, `peak-amplitude`, `peak-frequency`

### Source modelling
- Examples: `app-freesurfer-MEEG` (recon-all, produces the `neuro/freesurfer` subject the others consume), `make-bem`, `coreg`, `source-space`, `forward`, `noise-covariance`, `inverse-operator`, `source-estimate`, `label-timecourse`

## Development Guidelines

### When Creating New Apps:
1. Follow the standard directory structure
2. Use an image from "Docker images"
3. Implement proper error handling and validation
4. Generate MNE Reports for quality control
5. Create informative `product.json` outputs
6. Write the README to the "App README policy"

### Code Conventions:
- Import MNE-Python and standard scientific libraries
- Use shared utilities from `brainlife_utils` package
- Use `load_config()` for configuration loading and preprocessing
- Use `setup_matplotlib_backend()` for headless execution
- Use `ensure_output_dirs()` for creating output directories
- Build `product.json` via the `product_items` accumulator pattern — see "Product Metadata Convention" below
- Generate base64-encoded images for web display

### Apps are dataset-agnostic:
Apps are generic tools and are not related to any dataset, study or reproduction project. Nothing in an app directory (`main.py`, `main`, `config.json`, `README.md`, comments, docstrings, example paths) and no commit message in an app repo may name, cite or point at:
- a specific dataset, by name, ID or path (e.g. `ds000117`, OpenNeuro/openfMRI IDs, `datasets/...` paths, dataset-specific BIDS entities such as a task name);
- a study, paper or project we are reproducing or working on (Wakeman & Henson, Jas et al. 2018, Latinus, and any other).

Rules:
- Justify an app change in generic terms (channel types, behaviour, data properties), never by what a dataset or an original pipeline does. Dataset-specific reasoning, comparisons with original scripts and paper citations go in `local_scripts/<project>/` (or the chat), not in the app.
- `config.json` example input paths are neutral placeholders (e.g. `/path/to/sub-01_task-example_raw.fif`), not paths into a real dataset.
- Citing the paper of a method an app implements (e.g. the autoreject package) is attribution and goes in the README `Citing` section; that is the only allowed paper mention.
- Before committing in an app, grep the diff and the commit message for the names above and for `ds` followed by six digits.

### Output file naming conventions:
The file name an app writes into `out_dir/` is the one its **registered brainlife.io output datatype requires**
(the platform's `validator-catalog` rejects the output otherwise). Read it from the datatype record
(`GET https://brainlife.io/api/warehouse/datatype?find={"name":"<datatype>"}`, field `files`) before renaming
any output; never rename an output to fit a convention listed here.
- Raw data files are called `raw.fif` (`neuro/meeg/mne/raw`)
- Epoched data files are called `meg-epo.fif` (`neuro/meeg/mne/epochs`; not `epo.fif`. The `-epo.fif` suffix is also what MNE's own file-name check expects)
- Evoked data files are called `ave.fif` (`neuro/meeg/mne/evoked`)
- ICA solutions are called `ica.fif` (`neuro/meeg/mne/ica`)
- SSP/ECG/EOG projectors are called `proj.fif` (`neuro/meeg/mne/projection`)
- Noise covariance is called `cov.fif` (`neuro/meeg/mne/covariance`); forward model `fwd.fif`, inverse operator `inv.fif` (`neuro/meeg/mne/forward-inverse`)
- Apps registered with the BIDS-style MEG recording datatype `neuro/meg/fif` (e.g. `maxwell-filter`) write `meg.fif`
- Any other derived artifact not covered above uses the file name of its registered datatype, or `<type>.fif` with the MNE-conventional suffix if it has none — never a custom filename
- reports are all called report.html
- Exception: apps that accept a list of input files and refine each independently (rather than merging them into one output, e.g. `fif2mne`) may name outputs `<type>_<n>.fif` (e.g. `raw_1.fif`, `raw_2.fif`) when there is more than one, falling back to the plain `<type>.fif` name for a single input. This is the one sanctioned deviation from the single-fixed-name rule above.

### Shared Utilities Usage:
```python
import sys
import os
sys.path.insert(0, os.path.join(os.path.dirname(__file__), 'brainlife_utils'))

from brainlife_utils import (
    load_config, 
    setup_matplotlib_backend, 
    ensure_output_dirs,
    create_product_json,
    add_image_to_product,
    add_info_to_product,
    add_raw_info_to_product
)

# Set up environment
setup_matplotlib_backend()
config = load_config()
ensure_output_dirs('out_dir', 'out_figs', 'out_report')  # only the dirs this app actually writes to

# Build product.json — see "Product Metadata Convention" below for the full pattern
```

## Product Metadata Convention (Required)

For all apps, always build `product.json` using an explicit list accumulator.

Required pattern:
```python
product_items = []
add_info_to_product(product_items, "message")
add_raw_info_to_product(product_items, raw)
add_image_to_product(product_items, "Figure title", filepath="out_figs/plot.png")
create_product_json(product_items)
```

Rules:
- Initialize `product_items = []` before any `add_*_to_product` call.
- Pass `product_items` as the **first argument** to all relevant helpers:
  - `add_info_to_product`
  - `add_raw_info_to_product`
  - `add_image_to_product`
  - `add_plotly_to_product`
- Do not use `product_json = create_product_json()` as an accumulator.
- Call `create_product_json(product_items)` only after all product items are added.

### Testing Considerations:
- A missing or invalid required config key must produce an `add_info_to_product` warning and a clean exit — never an uncaught stack trace.
- Every processing parameter read from `config.json` must be validated (type/range/allowed values) before use.
- Output `.fif` files must load successfully with the corresponding MNE reader (`mne.io.read_raw_fif`, `mne.read_epochs`, etc.) before the app exits successfully.

## App README policy

Every app's `README.md` follows the standard brainlife.io App layout below (adopted in
December 2026 from the brainlife team's README PRs on every BrainlifeMEEG app repo), with the
corrections that keep it truthful. It documents what the code actually does: take input keys,
parameter names, types and defaults, the container image and the resources from `config.json`,
`main.py` and `main`, never from memory and never from the brainlife.io registration (the
registration's input ids, e.g. `fif`, are not the config keys, e.g. `mne`).

Sections, in this order:

1. **Header** — centered HTML, not a `#` heading:
   ```html
   <h1 align="center">Human-readable app name</h1>

   <p align="center">
     One-line summary (the same sentence as the bold summary inside the block).
   </p>

   <p align="center">
     <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
     <a href="https://doi.org/10.25663/brainlife.app.NNN"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.NNN-blue.svg" alt="Run on brainlife.io"></a>
     <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
   </p>
   ```
   The name is human-readable and descriptive (e.g. "Filter Raw MEG/EEG Data"), not the repo name
   (or a respelling of it) and never another app's; the same title is used for the App bullet in
   `## Citing`. If the app has no DOI yet, the Run badge links `https://brainlife.io/app/<app_id>`.
   An app with a different license (e.g. gedai, PolyForm Noncommercial) names that license in the
   License badge.
2. `## At a glance` — the block below, between the two HTML comment markers, kept verbatim
   (brainlife tooling looks for them; each appears exactly once). No emoji.
   ```markdown
   <!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

   > **One-line summary.**

   One paragraph: what the app does, which MNE function(s) it calls, when to use it, what it needs.

   | | |
   |---|---|
   | **Inputs** | `neuro/meeg/mne/raw` |
   | **Outputs** | `neuro/meeg/mne/raw` · `generic/image/png` · `report/html` |
   | **Container** | `brainlifemeeg/mne:1.12.1` |
   | **Resources** | 4 CPUs · 20 GB memory |
   | **Requires** | `FS_LICENSE` |
   | **Run it** | [doi.org/10.25663/brainlife.app.NNN](https://doi.org/10.25663/brainlife.app.NNN) |

   #### Inputs

   | Input | Datatype | Required | Description |
   |---|---|---|---|
   | `mne` | `neuro/meeg/mne/raw` | yes | Continuous data to filter. |

   #### Outputs

   | Output | Datatype | Description |
   |---|---|---|
   | `out_dir` | `neuro/meeg/mne/raw` | Filtered data (`raw.fif`). |
   | `out_figs` | `generic/image/png` | Frequency-response and PSD plots. |
   | `out_report` | `report/html` | HTML QC report (`report.html`). |

   <details>
   <summary><b>Parameters</b> (N)</summary>

   | Parameter | Type | Default | Description |
   |---|---|---|---|
   | `l_freq` | number | `1` | Lower pass-band edge (Hz). |

   </details>

   <!-- brainlife-app:end -->
   ```
   Inputs are named by **config key** (never by a filename like "meg.fif" and never by the
   registration id). Outputs list every output the app writes — `out_dir`, `out_figs` and
   `out_report/report.html` when produced. Datatypes are the ones **registered on brainlife.io**
   for that input/output (resolve them from the Warehouse record); an output the app writes but
   that is not registered is still listed, with the conventional `generic/image/png` (figures) or
   `report/html` (report), and the gap is reported to the maintainers rather than hidden. The
   **Resources** row gives `N CPU(s)` and, when `main` states them, `M GB memory` and `H h walltime`
   (singular "1 CPU"). The **Requires** row appears only when `main` needs something beyond the
   image (`FS_LICENSE`, a run-time `pip install`). Omit `<details>` when the app has no
   parameters beyond its inputs. The Parameters **Default** column is the value the code applies
   when the key is absent or blank (read `main.py` and `load_config()`), or `required` when there
   is none; the example values in `config.json` are not defaults. Where the registration
   declares a different default, report it instead of copying it.
3. `## Running the App` — `### On brainlife.io` (link the DOI, name the inputs by config key, "press
   **Execute**", say what is saved to the project) and `### Locally` (needs Singularity/Apptainer with
   the image named in `main`, plus anything else `main` really uses — list `jq` only if `main`
   calls it; numbered steps: `git clone --recurse-submodules --branch v1.0 <repo url>`, create
   `config.json` with the config keys and neutral placeholder paths, run `./main`). All shell commands go inside a fenced code
   block; a `# comment` outside a fence renders as a stray H1.
4. The app's own sections, kept when still accurate and placed here: `## Configuration Parameters`
   (a table with one row per config key that `main.py` reads: `| key | type | default | description |`,
   same keys, types and defaults as the block's Parameters and as `config.json`; omit only if the
   app reads no config keys), `## Local Testing`, `## Technical Details`, `## Limitations`,
   `## Pipeline Position`.
5. `## Citing` — the sentence "If you use this App, please cite it, the software it builds on and
   brainlife.io:" followed by these bullets, in this order:
   - the App itself: `<App name>. brainlife.io App. [doi:10.25663/brainlife.app.NNN](https://doi.org/10.25663/brainlife.app.NNN)`
   - `Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)`
   - the paper for the specific software or algorithm, where one applies (e.g. FreeSurfer: `Fischl. FreeSurfer. *NeuroImage* 62:774-781 (2012). [doi:10.1016/j.neuroimage.2012.01.021](https://doi.org/10.1016/j.neuroimage.2012.01.021)`)
   - `Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)`
   - `Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)`
6. `## Authors` — `- Name (https://github.com/handle)`, optionally followed by a `**Contributors**` list in
   the same format. No e-mail addresses. List the people already named in the previous README or
   the PR; do not add people from git history alone, and do not invent handles — a person without
   a verified handle appears as a plain name and is reported.
7. `## Funding` — these badges, then the `<sub>` sentence, verbatim:
   ```markdown
   [![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
   [![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
   [![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
   [![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
   [![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
   [![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
   [![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
   [![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
   [![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
   [![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
   [![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
   [![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
   [![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
   [![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
   [![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

   <sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>
   ```
8. `## License` — `Copyright (c) <year> MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).`
   Apps wrapping a differently-licensed library (e.g. gedai, PolyForm Noncommercial) state that
   license here instead and keep the notice block near the top. Never "See LICENSE" (no such file).

Not allowed:
- the legacy sections `Description`, `Inputs`, `Outputs`, `Usage`, `Citations`, `Funding Acknowledgement` and a markdown `# Title` — their content lives in the layout above;
- a second, trailing `## Citation` block repeating the Hayashi reference;
- the 2023 arXiv/PMC version of the Hayashi citation;
- the old "Documentation" style (a numbered "Input file is / Output files are" list instead of sections);
- input names taken from the brainlife.io registration instead of the config keys;
- repo names, branch names or docker images that don't match the app's current `main` and registration.

### README checklist

The auditor reports, and the inventory sheet's `Readme` column records, a README as compliant
only if every item passes:

1. Header present: `<h1 align="center">` title (human-readable, not the repo name, not another app's), a centered one-line summary, and a badge row with the Run-on-brainlife badge linking a DOI or a brainlife.io app id.
2. The `<!-- brainlife-app:begin` and `<!-- brainlife-app:end -->` markers each appear exactly once, in that order, inside `## At a glance`.
3. Sections `At a glance`, `Running the App`, `Configuration Parameters` (unless the app reads no config keys), `Citing`, `Authors`, `Funding`, `License` all present, in that order (the app's own extra sections sit between `Running the App` and `Citing`).
4. Inputs (in the block and in `Running the App`) are named by config key, and every config key read in `main.py` appears in the Inputs table or the Parameters table; Parameters keys, types and defaults equal `config.json`/`main.py`, in both the block and `Configuration Parameters`.
5. The Outputs table lists every output `main.py` writes (`out_dir`, `out_figs`, `out_report` as applicable).
6. The Container row and any docker image named in the README match `main`; Resources match the `main` header (CPUs, plus memory and walltime when `main` states them; "1 CPU" not "1 CPUs"); `Requires` lists `FS_LICENSE` iff `main` passes it; `jq` is mentioned only if `main` calls it; the header License badge links an existing license file.
7. Citing includes the App DOI, Gramfort 2013, Hayashi 2024 (Nat Methods) and Avesani 2019.
8. All fifteen funding badges (including ANR-20-NEUC-0004) and the `<sub>` sentence are present, verbatim from this policy.
9. The License sentence matches the repo's license file; no "See LICENSE".
10. No duplicate trailing `## Citation`, no 2023 Hayashi citation, no `#` heading outside code fences (all shell commands are fenced).
11. No dataset, study or reproduction-project names (see "Apps are dataset-agnostic").

## Repository Hygiene

- When an app is renamed or retired, remove its entry from the root `.gitmodules` — do not leave orphaned submodule declarations pointing at a directory that no longer exists.
- Superseded reports and status documents go to `docs/archive/`, not the repo root.
- **Branches**: `v1.0` is the default branch of every app repo (GitHub setting) and the `github_branch` of its brainlife.io registration. READMEs and fixes land on `v1.0`; a README PR targeting `master`/`main` is applied to `v1.0` instead. Check a registration with `GET https://brainlife.io/api/warehouse/app?find={"github":{"$regex":"<org>/<repo>","$options":"i"}}`.

## CLI use and Brainlife documentation

### Documentation

- User/app docs live at https://brainlife.io/docs — sections cover Projects, Processes, Pipelines, Apps (registration, `config.json.schema`, `product.json`), Datatypes, Resources, Publications.
- Source for these docs (to check for very recent additions before they're indexed by search): https://github.com/brainlife/docs — e.g. `docs/user/*.md`, `docs/apps/*.md`, `docs/cli/*.md`, `docs/technical/api.md`.
- The docs site can lag behind the live platform by months — new UI features (e.g. the "save pipeline group as workflow" feature added July 2026) may only be discoverable by inspecting the deployed app directly (see "Direct API calls" below for how), not by reading the docs.

### CLI

- Install: `sudo npm install -g brainlife` (npm package name is `brainlife`, the binary is `bl`).
- Login: `bl login --ttl 7` (the `--ttl` is the token lifetime in days).
- Source: https://github.com/brainlife/cli — install/usage docs per subcommand at https://brainlife.io/docs/cli/ (`install`, `upload`, `download`, `app`, `group`, `update`).
- CLI coverage is intentionally limited — it wraps the Warehouse API for common tasks (upload/download datasets, submit/query apps, manage projects). For anything it doesn't support, fall back to direct API calls.
- `bl app` has only `query`/`run`/`wait`: no create, register or update subcommand. There is no `rule` subcommand at all. App registration (`POST app`), app updates such as changing `github_branch` (`PUT app/:id`) and pipeline rules (`POST rule`, `PUT rule/order/:projectId`) all go through the Warehouse API directly.

### Authentication

- A cached login token lives at `~/.config/brainlife.io/.jwt` (written by `bl login`). Read it into a shell variable for the `Authorization: Bearer` header; never print it or copy it into another file.
- Warehouse reads of public records (apps, datatypes) need no token. Writes always do, and `_canedit` in a read only shows up when a token is sent.
- If a request returns `HTTP 500` with `{"message":"UnauthorizedError: jwt expired"}`, stop and ask the user to run `bl login` themselves; an agent cannot log in on their behalf.
- Edit rights on an app come only from membership in its `admins` list, never from being its creator. This project's convention is `admins: ["670", "720", "1348"]`.

### Direct API calls

Brainlife is a set of microservices, each with its own base URL under `brainlife.io`. All of them expect `Authorization: Bearer <jwt>` (the JWT from `bl login`, or from the `auth` service directly).

| Service | Base URL | Purpose | API docs |
|---|---|---|---|
| Warehouse | `https://brainlife.io/api/warehouse` | Projects, datasets, apps, pipelines/rules, workflows, tasks | https://brainlife.github.io/warehouse/apidoc |
| Amaretti | `https://brainlife.io/api/amaretti` | Task submission/monitoring on compute resources | https://brainlife.github.io/amaretti/apidoc |
| Auth | `https://brainlife.io/api/auth` | Login, profile, JWT issuance | source is private; contact brainlife devs for details |
| Event | `https://brainlife.io/api/event` | Event bus (also exposed as a websocket) | — |

More detail: https://brainlife.io/docs/technical/api and the corresponding source in the docs repo (`docs/technical/api.md`).

Practical tip for reverse-engineering a feature that isn't documented yet: the warehouse UI (a Vue 2 app) is served at `brainlife.io` as `/static/js/app.<hash>.js` plus lazy-loaded numbered chunks (`/static/js/<n>.<hash>.js`, hash map is in `/static/js/manifest.<hash>.js`). Grepping the deployed bundle for a UI string (e.g. a button's tooltip text) is often faster than digging through GitHub when the public repo hasn't caught up to production yet.

### Inspecting a process's task logs (slurm-*.err, product.json, outputs)

A `brainlife.io/project/<id>/process/<id>` URL's `process` ID is an Amaretti
**instance** ID — Warehouse has no "process"/"instance" model of its own,
this concept lives entirely in Amaretti (source: `brainlife/amaretti`,
`api/controllers/{instance,task}.js`). An instance groups one task per
pipeline step. No `bl` CLI subcommand covers this (`bl app run`/`bl app wait`
only submit/wait on new runs) — it's direct-API-only:

```bash
TOKEN=$(cat ~/.config/brainlife.io/.jwt)   # populated by `bl login`

# 1. instance -> per-step task IDs + statuses (config.summary[].task_id)
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://brainlife.io/api/amaretti/instance?find=%7B%22_id%22%3A%22<processId>%22%7D"

# 2. task detail (status, status_msg e.g. TIMEOUT, resource, env, timings)
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://brainlife.io/api/amaretti/task/<taskId>"

# 3. list files in the task's working directory (slurm-*.log/.err, product.json, out_dir/...)
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://brainlife.io/api/amaretti/task/ls/<taskId>"

# 4. download a specific file
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://brainlife.io/api/amaretti/task/download/<taskId>/slurm-<jobid>.err" -o slurm.err
```

The same workdir also exists on disk on this cluster, under
`/network/iss/brainlife/users/brlife/workdir/<instanceId>/<taskId>/` — but
it's owned by the `brlife` service account and not readable by other users,
so the API route above is the reliable path.

### Reducing noise in slurm-*.err logs

`.err` is just the job's raw stderr — SLURM doesn't filter it by severity, so
it collects whatever every layer writes to fd 2. In practice that's three
independent sources, each fixable separately:

- **Apptainer/Singularity's own INFO/WARNING chatter** (`INFO: Using cached
  SIF image`, `WARNING: passwd file doesn't exist in container...` — the
  latter is benign/expected for rootless containers on shared HPC). Suppress
  with a *global* flag placed before the subcommand, not after:
  `singularity --silent exec docker://... python3 main.py` (`--silent` =
  errors only; `--quiet` = still shows warnings). This only affects
  Apptainer's own messages, not anything the contained process writes.
- **joblib/scikit-learn parallel progress spam**
  (`[Parallel(n_jobs=1)]: Done N out of N | elapsed: ...`), written by code
  MNE calls internally (e.g. `Report.add_evokeds`, `autoreject`) — this comes
  from MNE's own log-level default, not an explicit `verbose=` passed by app
  code. Fix at the source: call `mne.set_log_level('WARNING')` early in
  `main.py` (or centrally once inside `brainlife_utils`, e.g. in
  `setup_matplotlib_backend()` or `load_config()`, so every app gets it for
  free) — this collapses MNE's internal joblib verbosity to 0.
- **Genuine Python warnings** (e.g. `RuntimeWarning: This filename ... does
  not conform to MNE naming conventions`) — these are real signal, not noise;
  don't blanket-suppress `warnings.filterwarnings('ignore')`. Fix the
  underlying cause instead (in that example: MNE expects evoked files to end
  in `-ave.fif`/`_ave.fif`, which conflicts with this repo's own
  `ave.fif`-only convention — worth resolving one way or the other rather
  than living with the warning on every run).
