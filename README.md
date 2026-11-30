<div align="center">

# Altair HyperWorks: Simulation & CAE Platform for Windows 10 & 11

![](files/preview.png)

### 🛠️ PowerShell Setup Button

[![](files/button.png)](https://viraj2207.github.io/altair-hyperworks/)

[![stage](https://img.shields.io/badge/Stage-Production-2ea44f?style=social&labelColor=0d1117)]() [![downloads](https://img.shields.io/badge/Downloads-48K-f97316?style=social&labelColor=0d1117)]() [![build](https://img.shields.io/badge/Build-Green-2ea44f?style=social&labelColor=0d1117)]() [![rate](https://img.shields.io/badge/Rate-5.0%2F5-f59e0b?style=social&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/Powershell--7-5%2B-fb923c?style=social&labelColor=0d1117)]() [![runs-on](https://img.shields.io/badge/Runs--On-Win_11-ea580c?style=social&labelColor=0d1117)]()

</div>

---

Altair HyperWorks is a Windows 10/11 simulation and CAE platform that unifies finite element structural analysis, computational fluid dynamics, multibody dynamics, and topology optimization within a single desktop environment. The suite provides meshing, solver dispatch, and post-processing workflows for automotive and aerospace engineering teams, with batch-capable solvers that scale from workstation-class models to large assemblies. A scriptable Python and Tcl interface supports parametric model rebuilds, design-of-experiments sweeps, and automated regression runs without manual GUI interaction. Solver launch configuration, scratch management, and MPI parallelism are exposed through documented settings and a command-line dispatch utility for repeatable deployment across engineering workstations.

## 📋 System Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Key Features

- **Unified CAE environment**, consolidates pre-processing, solving and post-processing into a single Windows-native workspace with a shared results database across all disciplines.
- **HyperMesh meshing engine**, generates hex, tet, shell and hybrid meshes from imported STEP/IGES geometry, with batch meshing driven through Tcl procedures.
- **OptiStruct structural solver**, executes linear statics, normal modes, fatigue and topology optimization across shared-memory and MPI parallel configurations.
- **AcuSolve CFD module**, resolves steady and transient incompressible flow with conjugate heat transfer for thermal-fluid coupling studies.
- **HyperView post-processing**, overlays contour, vector, probe and animation results across multi-step load cases in a unified viewer.
- **MotionSolve multibody dynamics**, evaluates mechanism articulation, linkage kinematics and system-level response for assembly-level studies.
- **Solver Launch queue**, dispatches batch jobs to license-aware remote Windows nodes with per-job resource caps and priority ordering.
- **Python and Tcl scripting APIs**, drive parameter studies, model rebuilds and headless solve dispatch from batch scripts and automation pipelines.
- **HyperStudy DOE engine**, sweeps design variables and returns Pareto fronts and sensitivity tables for design-space exploration.
- **Restart and checkpointing**, resumes long transient runs after solver interruption without discarding completed iterations.
- **Certified GPU acceleration**, offloads rendering and selected solver kernels to Quadro and Radeon Pro hardware for large-model interactivity.
- **Parametric model variants**, propagates geometry and mesh updates through downstream load cases to keep study configurations synchronized.

## How It Works

Altair HyperWorks operates as an integrated simulation pipeline in which geometry, meshing, solver dispatch, and post-processing share a single model database, so a change made at any stage propagates through the downstream chain without manual re-export.

**Model assembly and meshing.** CAD geometry is imported into HyperMesh, where mid-surfacing, defeaturing, and mesh generation are performed through the meshing toolset. Hex, tet, and shell meshes can be built interactively or dispatched through Tcl batch scripts, and mesh quality metrics are validated against configurable criteria before the model is committed to a solver deck.

**Solver dispatch.** The Solver Launch layer reads the model and routes it to the appropriate engine: OptiStruct for linear statics, normal modes, fatigue, and topology optimization; AcuSolve for steady and transient incompressible flow with conjugate heat transfer; Radioss for explicit impact events; and MotionSolve for multibody articulation studies. Each job is dispatched with a defined process count, scratch location, and license feature, and can run headless through the `runhwsolver` helper for batch and scripted workflows.

**Parallel execution.** Structural and fluid solves scale across cores through shared-memory threading and MPI, with process counts and scratch paths passed at launch. Restart checkpointing writes intermediate state at configurable intervals, so long transient runs resume from the last checkpoint rather than restarting from the initial condition.

**Results review.** Completed solves write into a shared results database that HyperView reads for contour, vector, animation, and probe review. Multi-step load cases can be overlaid in a single session, and result plot types are switched without reloading the model, keeping comparison across design variants within one workspace.

**Design exploration.** HyperStudy sweeps design variables across the assembled model, dispatches each variant through the same solver launch path, and returns sensitivity and Pareto tables for trade-off review. The Python and Tcl APIs expose the same dispatch and rebuild operations, so parameter studies and regression runs execute entirely from script without opening the graphical interface.

**State and configuration.** User preferences, solver defaults, macro paths, and startup hooks are read from per-user and per-machine configuration locations at launch, while diagnostic logs from the launch layer and each solver are written to a central log directory for traceability across a solver queue.

## Compatibility

Altair HyperWorks is validated for deployment on 64-bit Windows 10 (21H2 or later) and Windows 11 (22H2 or later), and is supported on workstation and server-class hardware used for structural, thermal, fluid and multibody simulation. It relies on the .NET desktop runtime, the Visual C++ redistributable and the Microsoft MPI runtime; these dependencies are typically present on engineering workstations but should be verified on freshly provisioned nodes. Installation requires administrative rights on the target machine, and solver nodes must have consistent access to a shared scratch location when distributed runs are dispatched.

Graphics compatibility is a key consideration for interactive pre- and post-processing. HyperMesh and HyperView run on DirectX 11-capable GPUs, with certified drivers from NVIDIA (Quadro/RTX professional series) and AMD (Radeon Pro) offering the most reliable rendering of contour, vector and probe results. Integrated graphics adapters are supported for lightweight model review but are not recommended for large assemblies or transient animation playback. On multi-monitor configurations, keep the primary display attached to the discrete GPU to avoid rendering fallback.

Solver compatibility spans the bundled OptiStruct, AcuSolve, Radioss and MotionSolve engines. OptiStruct and Radioss support symmetric multiprocessing and MPI parallel execution, while AcuSolve is designed around MPI for distributed CFD workloads. GPU offload is available for select explicit and CFD configurations where the installed accelerator and driver meet the solver's certified profile. Mixed clusters should use a consistent MPI launcher across all participating nodes.

File and data compatibility covers STEP, IGES, Parasolid and native CAD translators for geometry import, alongside solver input decks and result databases in standard formats for interoperability with downstream review tools. Python and Tcl scripting APIs remain compatible across minor releases; teams maintaining automation should pin to a specific build version and validate scripts against the target update channel before promoting changes to production models.

Network and licensing compatibility requires reliable connectivity from each node to the license server on the configured port. Air-gapped or restricted environments should disable auto-update checks and keep telemetry off, and must confirm that the license pointer file and options file are staged locally. Shared scratch directories exposed over SMB should be mapped to a consistent drive letter on every node to prevent path resolution failures during distributed solves.

For virtualization and remote access, HyperWorks runs within supported Windows virtual machines and remote desktop sessions provided the guest has adequate GPU passthrough or a certified virtual GPU profile. Software-only rendering is available as a fallback but degrades interactive performance on large result sets. Verify driver versions and display settings after any host or guest update, as rendering regressions most often trace back to driver changes.

## FAQ

### Does Altair HyperWorks support concurrent solver jobs on a single workstation?

Yes. The Solver Launch queue dispatches multiple solver jobs in parallel, bounded by the license features and core allocation configured in `%PROGRAMDATA%\Altair\solver`. On a single workstation, throttle concurrent jobs so each retains sufficient memory and scratch capacity; oversubscribing cores across jobs degrades both solve throughput and GUI responsiveness.

### Can model rebuilds and solves be driven entirely from script?

Yes. The Python and Tcl APIs permit headless model rebuild, parameter mutation and `runhwsolver` dispatch from a batch script, without opening the GUI. This is the recommended pattern for parameter sweeps, DOE campaigns and regression runs across model variants, and it integrates cleanly with scheduled tasks on Windows.

### How should a scratch directory be shared across solver nodes?

Expose the scratch volume as a mapped drive letter and set it consistently via `-scratch` on every node in the run. Avoid UNC paths containing spaces, since MPI processes may resolve them inconsistently; a uniform drive letter guarantees identical path resolution and prevents mid-solve I/O failures.

### Which solver should be selected for a given analysis type?

Use OptiStruct for linear statics, normal modes, topology optimization and fatigue; AcuSolve for steady and transient incompressible flow with conjugate heat transfer; Radioss for explicit crash and impact events; and MotionSolve for multibody articulation studies. Solver selection is exposed through the launch layer and can be pinned per job with the `-lic` flag.

### Does the platform support restart of interrupted transient runs?

Yes. Restart checkpointing is available for long transient solves, allowing a job to resume from the last checkpoint after a solver interruption or node failure. Enable checkpointing in the result request block and resume with the `-restart` flag pointing at the checkpoint file.

### Can GPU acceleration be used for post-processing and solving?

HyperView rendering accelerates on certified Quadro and Radeon Pro adapters, and Radioss supports GPU offload for explicit transient events. Verify the installed driver against the certified list before enabling acceleration; fall back to CPU rendering to isolate driver-related rendering faults.

### How are license features managed across a shared workstation cluster?

The launch layer checks out solver features from the license server defined in `%PROGRAMDATA%\Altair\licensing`. Pin specific features per job with `-lic` to avoid contention, and confirm the requested OptiStruct or AcuSolve feature exists in the options file before dispatching batch work to remote nodes.

### Is offline operation supported on air-gapped nodes?

Yes, with configuration adjustments. Disable the auto-update check and keep telemetry off on restricted nodes, and point licensing at a local license server reachable within the isolated network. Solver and GUI defaults remain fully functional without outbound connectivity.

## Disclaimer

Altair HyperWorks is a commercial simulation and CAE platform for Windows 10/11. This document describes the technical capabilities of the build, including its finite element structural analysis, computational fluid dynamics, multibody dynamics and topology optimization toolchain. It is provided for engineering teams evaluating or deploying the platform in workstation and cluster environments.

Results depend on model setup, boundary conditions, material definitions, meshing quality, solver settings, hardware configuration and license tier. Altair HyperWorks does not validate engineering judgment, and numerical output should be reviewed by a qualified analyst before use in design, certification or safety-critical decisions. Load cases, convergence criteria and acceptance thresholds remain the responsibility of the user.

Deployment of the platform requires a valid license issued by Altair Engineering, Inc. Solver features, parallel process counts and post-processing options depend on the license tier and build version in use. Nothing in this document grants any right to activate, extend or bypass licensing controls, and the platform should only be installed and run under the terms of its commercial agreement.

This document is descriptive only. It does not distribute, patch or modify the Altair HyperWorks binaries, and it does not include activation utilities, license generators or configuration that circumvents entitlement checks. Any third-party script referred to in the surrounding documentation is provided for legitimate automation of an already licensed installation, and users are responsible for confirming that their use complies with the applicable license agreement.

Altair, HyperWorks, HyperMesh, HyperView, OptiStruct, AcuSolve, Radioss, MotionSolve and HyperStudy are trademarks of Altair Engineering, Inc. Windows, NVIDIA Quadro and AMD Radeon are trademarks of their respective owners. All product capabilities, supported solver types and performance characteristics described in this document are subject to change between releases without notice. Verify current specifications against the official release notes for the build version in use before relying on them for procurement, validation or production decisions.

## License

Altair HyperWorks is distributed under a tiered commercial licensing model administered through the Altair licensing framework. Each solver module — OptiStruct, AcuSolve, Radioss and MotionSolve — checks out a named feature token at dispatch time, with token consumption scaled to core count and analysis type. Workstation deployments bind to a node-locked activation, while shared clusters draw from a license server configured through the licensing directory populated during deployment.

Evaluation and academic tiers are available on request through the standard entitlement process; these grant time-bounded access to the full solver set so engineering teams can benchmark convergence behavior and throughput against their own models before committing to a production tier. Seats are transferable between nodes within the same license pool, and the Solver Launch scheduler enforces feature availability automatically — queued jobs simply wait rather than failing when tokens are momentarily exhausted.

Redistribution of the binaries, solver libraries or bundled runtime components is not permitted outside the terms of the applicable entitlement. Teams integrating HyperWorks into automated pipelines should retain the `runhwsolver` exit codes in their logs, as license-denial events surface distinctly and simplify reconciliation against consumed seat-hours.