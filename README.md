# CVAE Bridge Design Studio

A generative design tool for low-carbon road bridges (slab, box-girder, and
steel–concrete composite families, single- and double-span). The application is
the execution layer of the framework described in the accompanying manuscript:
it proposes feasible, low-carbon conceptual designs and submits the selected
candidate to deterministic finite-element verification.

This repository distributes a **compiled, standalone build**. The trained models
and the deterministic logic are included as a runtime; the underlying model
**architecture and training code are not part of this distribution**.

## What the app does

Given a design context (bridge family and span configuration, plus span, wind,
seismic, ground, and concrete-availability inputs), the interface:

1. samples candidate designs from the trained conditional generator;
2. applies deterministic feasibility filters (geometry rules and
   accepted-neighbour reference checks);
3. ranks the feasible candidates by life-cycle global-warming potential
   (GWP₁₀₀);
4. on request, exports the chosen candidate to a SOFiSTiK FE template, runs the
   verification, and reports the parsed limit-state outcome.

The app only **orchestrates** these trained and deterministic components; it
contains no additional modelling logic.

## Requirements

- Windows 64-bit.
- **SOFiSTiK** (licensed, installed locally) — required only for the FE
  verification step. Generation, filtering, and GWP ranking work without it.
  Any installed version/location is supported: the app auto-detects SOFiSTiK
  under *Program Files*, and you can point it to a custom install via
  **SOFiSTiK → Set SOFiSTiK Installation Folder…** (or the `SOFISTIK_HOME`
  environment variable). The choice is saved per user.
- *(Optional)* an `OPENAI_API_KEY` environment variable to enable the
  LLM-assisted plain-language explanation of FE reports. Without it, the app
  falls back to a built-in rule-based explanation.

## Download

The compiled application is published as a **release asset**, not committed to
the repository. Download the latest `CVAE_Bridge_Design_Studio_win64.zip` from:

> **[Releases](https://github.com/amirxdbx/cVAE_Bridge/releases/latest)**

Extract it anywhere on a Windows 64-bit machine.

## Run

After extracting, launch the executable inside the extracted folder:

```
CVAE_Bridge_Design_Studio/CVAE_Bridge_Design_Studio.exe
```

Keep the `_internal/` folder next to the executable — it holds the runtime,
trained weights, and FE templates the app needs.

## Contents

Inside the extracted `CVAE_Bridge_Design_Studio/` folder:

| Item | Description |
|------|-------------|
| `CVAE_Bridge_Design_Studio.exe` | Compiled application launcher |
| `_internal/src/model…pyd` | cVAE **architecture, compiled to native code** (no source shipped) |
| `_internal/models/` | Trained model **weights**, preprocessors, latent priors, FE `.dat` templates, `reference_<tag>.csv` |
| `_internal/assets/` | Interface logos |
| `_internal/req/Reference_Models/` | SOFiSTiK reference templates |
| `_internal/` (rest) | Python runtime, PyTorch, and Qt libraries |

`reference_<tag>.csv` contains **only** the columns the deterministic filters
require; the full FE–LCA research inventory is not distributed.

## Building from source (maintainers)

The build compiles the sensitive `src/model.py` to a native `.pyd` (Nuitka
module mode), then bundles it with PyInstaller so the architecture is never
shipped as readable source:

```bash
python deploy/build_app_pyi.py
```

## Citation

If you use this software, please cite the associated manuscript (see the main
repository / publication).

## License

The compiled application and the distributed model weights are provided for
research and evaluation use. All rights reserved by the authors; redistribution
of the model weights or the compiled application may be subject to additional
terms. Contact the authors for other uses.
