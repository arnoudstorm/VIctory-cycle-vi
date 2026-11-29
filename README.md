# VIctory Cycle VI

### AMD, NVIDIA & Integrated Graphics Compatibility Research

**Experimental development | Low-memory optimization | Cross-vendor GPU compatibility**

VIctory Cycle VI is an experimental fork of VIctory and VIctory-NVIDIA, focused on improving graphics compatibility, memory efficiency, rendering correctness and performance across different hardware configurations.

The primary development target is currently the AMD Radeon 780M integrated GPU with 16 GB of shared system memory.

> This project is experimental. Stable gameplay, complete rendering correctness and universal hardware compatibility are not guaranteed.

---

## Current development status

**Last development update: November 29, 2026**

| Metric                            |           Result |
| --------------------------------- | ---------------: |
| Engineering phases reached        |               72 |
| Deduplicated benchmark attempts  |              177 |
| Valid launches                   |              166 |
| Measured runtime                 |   14,583 seconds |
| Latest passing workspace tests    |            1,138 |
| Latest failing workspace tests    |                3 |
| Ignored workspace tests           |               52 |

The deduplicated audit counts attempts, valid launches, and elapsed runtime. Startup, intro, and gameplay performance are measured separately. Historical results from private experimental builds apply to their recorded revisions and workloads. The public source build and launcher options are documented under Getting started.

---

## Hardware compatibility

| GPU                       | Compatibility                        | Status                   |
| ------------------------- | ------------------------------------ | ------------------------ |
| NVIDIA RTX 50             | Inherited upstream support           | Upstream tested          |
| NVIDIA RTX 40             | Inherited upstream support           | Experimental in Cycle VI |
| NVIDIA RTX 20/30          | Inherited DLSS and FSR functionality | Experimental             |
| AMD Radeon dedicated GPUs | Under investigation                  | Experimental             |
| AMD Radeon 780M           | Primary development target           | Partially functional     |
| AMD Radeon 680M           | Potential compatibility              | Untested                 |
| Intel Xe-LPG              | Planned investigation                | Untested                 |
| Intel Arc                 | Planned investigation                | Untested                 |
| Apple Silicon             | Future research                      | Untested                 |

DirectX 12 support alone does not guarantee compatibility.

## Primary development hardware

| Component        | Specification                 |
| ---------------- | ----------------------------- |
| Laptop           | HP Envy x360 14               |
| Processor        | AMD Ryzen 7 8840HS            |
| CPU architecture | Zen 4                         |
| CPU cores        | 8 cores / 16 threads          |
| GPU              | AMD Radeon 780M               |
| GPU architecture | RDNA 3                        |
| Compute units    | 12                            |
| System memory    | 16 GB shared memory           |
| Storage          | 1 TB NVMe SSD                 |
| Display          | 2880 × 1800 OLED, 120 Hz, HDR |
| Operating system | Windows 11                    |

Development includes battery-powered and AC-powered testing.

---

## System requirements

### Recommended

- Windows 10 or Windows 11, x64.
- AVX2-compatible processor.
- 32 GB RAM or more.
- DirectX 12-compatible graphics hardware.
- Current graphics drivers.
- NVMe or SATA SSD.
- System-managed Windows pagefile.
- Sufficient free storage for caches and diagnostic logs.

### Experimental low-memory configuration

- 16 GB system RAM.
- Integrated AMD graphics.
- Shared GPU memory.
- Reduced resource allocation pressure.
- Conservative pipeline scheduling.
- Emergency memory protection enabled.

Systems with 16 GB RAM may experience severe paging, allocation failures, rendering problems or application termination.

Intel integrated graphics has not yet been validated.

---

## Getting started

Use only authorized test content. The repository distributes compatibility-layer code, research documentation, and synthetic fixtures. Keep authorized title files and derived data outside the checkout. [Asset policy](docs/asset-policy.md)

### Quick Start

Install [Git](https://git-scm.com/), [Rust through rustup](https://rustup.rs/), and [Visual Studio C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) with **Desktop development with C++**, the x64 MSVC compiler and linker, and a Windows SDK. From the checkout, rustup selects Rust **1.98.1** and the `x86_64-pc-windows-msvc` target from [rust-toolchain.toml](rust-toolchain.toml).

```powershell
git clone https://github.com/arnoudstorm/VIctory-cycle-vi.git
Set-Location VIctory-cycle-vi
cargo build --release --locked -p victory
```

Cargo writes `target\release\victory.exe` with its default output settings. Keep that output location for the launchers. The first build needs network access for dependencies unless Cargo already has them cached. Building requires neither title files nor vendor graphics libraries.

### Launch an authorized title workload

From the checkout root, set `VICTORY_GAME_DIR` to the directory containing your authorized `game_scarlett_master.exe` and start the Series S preset. This launcher uses a prebuilt Pareto executable beside the script if present, otherwise it uses the Cargo release executable.

```powershell
$env:VICTORY_GAME_DIR = 'D:\victory-test\authorized-title'
.\Play-VIctory.cmd
```

For the inherited NVIDIA launcher, pass the executable path with `-Exe`, even when `VICTORY_GAME_DIR` or `victory.toml` is set. For a baseline without DLSS and with fresh settings, use Series S with `-Dlss off`. Saved F1 settings can override launch options.

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\play-nvidia.ps1 -Exe 'D:\victory-test\authorized-title\game_scarlett_master.exe' -SeriesS -Dlss off
```

The PowerShell launcher builds if the selected executable is missing. Rerun the Cargo build to refresh an existing binary after source changes. The launcher prints its log location at startup. Vendor dependencies are listed under [External graphics libraries](#external-graphics-libraries).

### Developer regression testing

Use a fresh PowerShell session with no title paths or experimental runtime overrides. The repository provides generated fixtures for synthetic regressions. GPU tests may require a working Direct3D 12 adapter. Leave ignored tests opt-in and check their prerequisites before selecting them.

```powershell
cargo test --locked --release -p victory-shader
cargo test --locked --release -p victory-gpu --lib
cargo test --locked --workspace --release --no-fail-fast
```

For tests or tools that need separate writable locations, set these overrides for the current PowerShell session. Keep persistent data outside the disposable cache.

```powershell
$env:VICTORY_CACHE_DIR = 'D:\victory-test\cache'
$env:VICTORY_DATA_DIR = 'D:\victory-test\data'
```

Alternatively, copy [victory.example.toml](victory.example.toml) to `victory.toml` and edit `[paths]`, or set `VICTORY_CONFIG` to an existing configuration file. Nonempty environment overrides take precedence. Leave `game_dir` and `test_titles` unset for synthetic-only work. For separately authorized title checks, `VICTORY_GAME_DIR` supplies the primary input directory and `VICTORY_TEST_TITLES` supplies semicolon-separated directories to tools that read it.

For diagnostics-only work, build `target\diag\victory.exe` separately. The PowerShell launcher selects it with `-Build diag`.

```powershell
cargo build --locked --profile diag -p victory --features diagnostics
```

---

## Settings and controls

The following settings are inherited from VIctory-NVIDIA and Foxhound. Their availability and behavior may differ between builds.

### Keyboard controls

| Key        | Function                       |
| ---------- | ------------------------------ |
| F1         | Open settings menu             |
| F3         | Open performance statistics    |
| Arrow keys | Navigate settings              |
| Enter      | Confirm selected settings      |
| Backspace  | Optional upstream MFG mod menu |

### Settings menu

| Setting              | Description                                   |
| -------------------- | --------------------------------------------- |
| CONSOLE              | Select console rendering profile              |
| DLSS                 | Configure NVIDIA upscaling                    |
| FRAME GENERATION     | Enable or disable generated frames            |
| FRAME GEN TYPE       | AUTO, DLSS or FSR 3                           |
| FRAME RATE CAP       | Configure frame-rate limit                    |
| RESOLUTION           | Configure rendering and output resolution     |
| RAY TRACING          | Configure inherited ray-tracing functionality |
| WATER LIGHT          | Configure water lighting passes               |
| MFG UNLOCKER         | Optional inherited NVIDIA mod integration     |
| STATS PANEL          | Toggle performance monitoring                 |
| EXPORT SAVE          | Export supported save data                    |
| IMPORT SAVE          | Import supported save data                    |
| SAVE AND RESTART NOW | Save settings and restart                     |

Settings marked LIVE can be changed without restarting, where supported.

Other settings require restarting the application.

### Settings storage

The inherited default storage directory is:

```text
%LOCALAPPDATA%\victory
```

The settings file is:

```text
victory-settings.txt
```

This directory may also contain:

- Shader caches.
- Pipeline caches.
- Runtime logs.
- Save data.
- Graphics SDK dependencies.
- Configuration files.

Do not delete save data or caches without making a backup.

---

## Rendering profiles

| Profile  | General purpose                                      |
| -------- | ---------------------------------------------------- |
| Series X | Higher rendering quality and resource requirements   |
| Series S | Lower rendering resolution and resource requirements |
| Low      | Experimental reduced-resource configuration          |
| LowMem   | Experimental memory-constrained configuration        |

Low and LowMem are development profiles. Their exact configuration depends on the experimental branch and benchmark harness.

---

## Upscaling and frame generation

### Inherited frame-generation compatibility

| Graphics hardware             | Technology                 | Limitations                                   |
| ----------------------------- | -------------------------- | --------------------------------------------- |
| NVIDIA RTX 50                 | DLSS Frame Generation      | Up to 6x in supported upstream configurations |
| NVIDIA RTX 40                 | DLSS Frame Generation      | Upstream 2x support                           |
| NVIDIA RTX 20/30              | AMD FSR 3 Frame Generation | Up to 2x                                      |
| AMD and other compatible GPUs | AMD FSR 3 Frame Generation | Experimental, upstream Series S limitation    |
| Intel integrated graphics     | Unverified                 | Not tested                                    |

These are inherited upstream capabilities, not independently verified Cycle VI results.

Frame generation does not increase native simulation performance and must be measured separately from rendered FPS.

### Frame generation settings

- AUTO: Automatically select an available technology.
- DLSS: NVIDIA frame generation where supported.
- FSR 3: AMD FidelityFX frame generation where supported.
- OFF: Disable frame generation.

### External graphics libraries

NVIDIA Streamline, DLSS and Reflex remain NVIDIA technologies.

AMD FidelityFX remains an AMD technology.

External proprietary graphics libraries are not redistributed by this repository. Their original licenses and distribution requirements apply.

Relevant upstream projects:

- [https://github.com/NVIDIA-RTX/Streamline](https://github.com/NVIDIA-RTX/Streamline)
- [https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK](https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK)

---

## Inherited launcher settings reference

The upstream launcher exposes the following configuration options.

These are documented for reference and may not be available in every Cycle VI build.

| Option        | Description                                    |
| ------------- | ---------------------------------------------- |
| FrameGen      | Enable frame generation                        |
| FrameGenX     | Select frame-generation multiplier             |
| Dlss          | Select DLSS quality mode                       |
| Fps           | Configure frame-rate limit                     |
| SeriesS       | Select reduced-resolution profile              |
| Res           | Configure rendering resolution                 |
| FrameGenReady | Prepare frame generation without enabling it   |
| FgType        | Select automatic, DLSS or FSR frame generation |
| Build         | Select release or diagnostic build             |
| More          | Supply additional runtime configuration        |

Consult the source code and upstream documentation for version-specific behavior.

---

## Performance monitoring
The inherited F3 statistics panel may display:

- Native rendered FPS.
- Frame-generation FPS.
- Frame time.
- Draw calls per frame.
- CPU submission time.
- GPU execution time.
- GPU submission waits.
- System RAM usage.
- GPU memory usage.
- Resource allocation statistics.
- Copy operations.

### Performance reporting guidelines
Always distinguish between:

1. Startup presentation.
2. Main menu.
3. Intro animation.
4. Cutscene rendering.
5. Interactive world rendering.
6. Sustained gameplay.

A high startup FPS does not demonstrate playable performance.

---

## Historical AMD observations
### Startup benchmark series

**Historical observations, unverified for the current public build.**

| Run          | Peak startup FPS |
| ------------ | ---------------: |
| Run 1        |              573 |
| Run 2        |              627 |
| Run 3        |              615 |
| Run 4        |              625 |
| Run 5        |              650 |
| Run 6        |              633 |
| Average peak |            620.5 |

The six sessions subsequently reached approximately 30 FPS during lightweight intro presentation.

These measurements were recorded on the Radeon 780M.

### Historical complex-rendering progression

**Historical observations, unverified for the current public build.**

| Milestone        | Reported peak FPS |
| ---------------- | ----------------: |
| Initial baseline |               0.3 |
| Milestone 2      |               0.7 |
| Milestone 3      |               1.4 |
| Milestone 4      |               2.1 |
| Milestone 5      |               3.0 |
| Milestone 6      |               3.7 |
| Historical peak  |               3.9 |

These measurements were not obtained under identical controlled conditions.
Stable gameplay remains unverified.

---

## Cycle VI engineering work
### Memory management
Research includes:

- Unified memory architecture behavior.
- GPU residency pressure.
- Overlapping resource allocations.
- Duplicate backing memory.
- Resource lifetime management.
- Physical memory exhaustion.
- System commit pressure.
- Command allocator management.
- Memory telemetry.
- Paging behavior.

### Shader correctness
Research includes:

- Shader instruction translation.
- Scalar condition-code correctness.
- GPU resource access.
- Indirect compute dispatch correctness.
- Cross-vendor behavior.
- Shader-cache validation.
- Synthetic shader regression tests.

### Pipeline management
Research includes:

- Pipeline compilation scheduling.
- Shader-cache reuse.
- Pipeline-library behavior.
- Parallel compilation.
- Initialization memory pressure.
- Driver-dependent pipeline failures.

### Synthetic validation results
Selected local experiments demonstrated:

| Experiment                    | Measured result                           |
| ----------------------------- | ----------------------------------------- |
| Shared backing memory         | 21.1% reduction                           |
| Allocation count              | 50% reduction                             |
| Snapshot bookkeeping overhead | 70.7% reduction                           |
| AMD indirect compute          | Correctness restored in synthetic tests   |
| Shader cache                  | Successful reuse of 384 synthetic shaders |

Synthetic improvements do not establish equivalent application performance gains.

---

## Upstream NVIDIA development
Cycle VI incorporates work from VIctory-NVIDIA and Foxhound.

The inherited upstream documentation reports:
- Improved descriptor allocation.
- Reduced dropped draw calls.
- Improved interface rendering.
- Improved intro presentation.
- GPU-based memory comparisons.
- DLSS integration.
- Frame-generation integration.
- Improved rendering and resource handling.
- Configurable lighting estimates.
- Performance monitoring.
- Configurable rendering profiles.

### Upstream benchmark hardware
- Ryzen 7 9800X3D.
- NVIDIA GeForce RTX 5070, 12 GB.
- 64 GB system RAM.
- Windows 11.

### Upstream reported results

**Historical upstream reports, unverified for the current Cycle VI public build.**

| Measurement               | Result                             |
| ------------------------- | ---------------------------------- |
| Opening rooms             | 26–30 rendered FPS                 |
| Frame generation          | 2x–6x                              |
| Earlier upstream baseline | 15–17 rendered FPS                 |
| Measured device losses    | None in the reported upstream runs |

These are upstream developers' measurements, not results achieved on the Cycle VI development laptop.

Foxhound's independent RTX 4070 SUPER measurements are available in its original documentation.

---

## Known issues
### Critical
- Physical RAM exhaustion.
- D3D12 out-of-memory failures.
- GPU residency pressure.
- Graphics device removal.
- Excessive paging.
- Inconsistent rendering stability.

### High priority
- Startup access violation reported on RX 7800 XT.
- Windows 10 compatibility investigation.
- Pipeline compilation delays.
- Resource lifetime validation.
- Unverified integrated E18 memory-sharing benefits.

### Other limitations
- Incomplete rendering correctness.
- Ray-tracing limitations inherited from upstream.
- Frame-generation memory overhead.
- Driver-dependent behavior.
- Intel compatibility unverified.
- Apple Silicon compatibility unverified.
- Experimental benchmark tooling.

---

## Troubleshooting

### Build failures

Run `rustc --version` and `cargo --version` from the checkout. If `link.exe`, `delayimp.lib`, or Windows SDK libraries are missing, verify the x64 MSVC tools and Windows SDK components in Visual Studio Installer. Reopen PowerShell or use Developer PowerShell for Visual Studio and retry the locked build. For a dependency download failure, start with the first Cargo error.

### Black screen or missing graphics dependencies

Check the launch log for Shader Model 6.6, D3D12 initialization errors, pending pipelines, or a blocked texture queue. On Windows 10, `D3D12\D3D12Core.dll` may be needed beside the actual runner. After building, `.\target\release\victory.exe get-d3d12` installs Microsoft's runtime beside that executable. If the menu or audio works and the scene stays black, try Series S with frame generation off and check memory pressure.

For missing DLSS or FSR support, check the startup notice and the vendor DLL locations. From the checkout root, `Get-NVIDIA-DLSS.cmd` fetches Streamline and `Get-AMD-FSR.cmd` fetches FidelityFX. The PowerShell launcher also honors `VICTORY_STREAMLINE_DIR` and `VICTORY_FIDELITYFX_DIR`.

### Application closes unexpectedly

Record:

- Exact error message.
- Available physical memory.
- System commit and commit limit.
- GPU memory usage.
- Graphics driver version.
- Runtime and crash logs.

### Common error codes
| Error      | General meaning         |
| ---------- | ----------------------- |
| 0x8007000E | Out of memory           |
| 0x887A0005 | Graphics device removed |
| 0x887A0006 | Graphics device hung    |
| 0x887A0007 | Graphics device reset   |
| 0xC0000005 | Access violation        |

An error code alone does not establish the underlying cause.

### Memory pressure

Check **Committed** under Task Manager’s **Performance > Memory**, and compare dedicated and shared GPU memory under **Performance > GPU**. On the Radeon 780M, GPU use draws on system RAM. If the system approaches its commit limit, check the page file and available SSD space. Retry with Series S and frame generation off.

- Close unnecessary applications.
- Keep the pagefile enabled and system-managed.
- Maintain sufficient free SSD space.
- Keep memory emergency protection enabled.
- Do not disable Windows security features.
- Stop testing if Windows becomes unresponsive.

See [Windows memory troubleshooting](docs/windows-memory.md).

### Windows 10
The inherited upstream implementation documents dependencies involving newer Direct3D 12 runtimes and Shader Model 6.6.
Windows 10 compatibility remains under investigation in Cycle VI.

---

## Reporting an issue
Please attach both the runtime log and crash log, where available.

### Runtime logs
```text
%LOCALAPPDATA%\victory\logs
```

Inherited log naming patterns include:

```text
victory-nvidia-play-<date>-<time>-<number>.log
victory-nvidia-<date>-<time>.log
```

### Crash logs
```text
%LOCALAPPDATA%\VIctory\data\7952987A\crashes.log
```
Additional crash logs may be located under:
```text
%LOCALAPPDATA%\VIctory\data\7952987A\temp
```

Exact paths may vary by build.
### Required information
```text
CPU:
GPU:
GPU architecture:
Dedicated VRAM:
System RAM:
Memory speed:
Windows version:
Windows build:
Graphics driver:
Runtime commit:
Executable SHA-256:
Rendering profile:
Launch arguments:
Power source:
HDR enabled:
Startup FPS:
Sustained rendering FPS:
Error code:
Reproduction steps:
```

Remove personal information, credentials and proprietary content before uploading logs.

Submit issues here:
[https://github.com/arnoudstorm/VIctory-cycle-vi/issues](https://github.com/arnoudstorm/VIctory-cycle-vi/issues)

---

## Development roadmap

### Cycle I — AMD and low-memory research
- [x] Radeon 780M compatibility investigation
- [x] Memory allocation telemetry
- [x] Shader correctness improvements
- [x] Synthetic memory-sharing validation
- [x] Pipeline scheduling investigation
- [x] Battery-powered benchmark testing
- [x] AC-powered benchmark testing
- [ ] Resolve critical memory exhaustion
- [ ] Establish reproducible rendering correctness
- [ ] Sustain 5 FPS in complex rendering
- [ ] Sustain 10 FPS
- [ ] Investigate higher performance targets
- [ ] Publish portable benchmark tools

### Cycle II — Cross-vendor research
- [ ] AMD dedicated GPU validation
- [ ] Windows 10 compatibility investigation
- [ ] Intel Xe-LPG investigation
- [ ] Intel Arc investigation
- [ ] Cross-vendor shader correctness testing
- [ ] Hardware-specific performance profiles

### Future research
- [ ] Apple Silicon feasibility
- [ ] Metal backend investigation
- [ ] ARM64 compatibility research
- [ ] Linux compatibility research
- [ ] Improved automated regression testing

Roadmap targets are research objectives, not guaranteed deliverables.

---

## Documentation

| Document                                   | Description                           |
| ------------------------------------------ | ------------------------------------- |
| [Architecture](docs/architecture.md)       | Runtime architecture                  |
| [Foxhound README](docs/README-foxhound.md) | Original upstream documentation       |
| [Findings](docs/findings.md)               | Upstream performance measurements     |
| [DLSS](docs/dlss.md)                       | NVIDIA upscaling and frame generation |
| [Linux and Proton](docs/linux-proton.md)   | Experimental Linux research           |
| [Ray tracing](docs/fork-ray-tracing.md)    | Rendering and lighting implementation |
| [Windows memory](docs/windows-memory.md)   | Memory troubleshooting                |
| [Asset policy](docs/asset-policy.md)       | Repository content requirements       |

Additional Cycle VI development reports are maintained on experimental branches and may not yet be published.

---

## Contributing
Contributions are welcome in the following areas:
- AMD graphics compatibility.
- Intel graphics compatibility.
- Shader correctness.
- Memory management.
- Resource lifetime validation.
- Synthetic benchmarks.
- Performance telemetry.
- Regression tests.
- Documentation.
- Reproducible bug reports.

Please keep changes focused and provide evidence supporting performance or correctness claims.
Do not submit proprietary game assets, unauthorized SDK materials or copyrighted executable content.

---

## Credits

This repository builds on substantial work from multiple independent developers and projects.

- [VIctory](https://github.com/Marvisak/VIctory) — Marvisak and contributors.
- [VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA) — NVIDIA compatibility and inherited runtime features.
- [Foxhound](https://github.com/readmet3xt-lab/foxhound) — Rendering and performance improvements.
- [fxceless/victory-fork](https://github.com/fxceless/victory-fork).
- [VIctory-7900XTX](https://github.com/avatarmanz/VIctory-7900XTX).
- [VIctory-Belobug-AMD](https://github.com/Belobug/VIctory-Belobug-AMD).
- [cool_fox](https://github.com/codec-d/cool_fox).
- [DexNom/VIctory](https://github.com/DexNom/VIctory).
- Additional contributors documented in upstream repository history.
- DueTonight and mikan123pro for upstream save-sharing testing.
- NVIDIA Streamline, DLSS and Reflex.
- AMD GPUOpen and FidelityFX.

Cycle VI development is maintained by [arnoudstorm](https://github.com/arnoudstorm), with AI-assisted engineering using Claude Code and OpenAI Codex.

Upstream achievements remain attributed to their original developers.

---

## License
GPL-3.0-or-later, inherited from VIctory and Foxhound.
See [LICENSE](LICENSE).
The upstream licensing exception is documented in [docs/asset-policy.md](docs/asset-policy.md).
All applicable upstream copyright notices, licenses and attribution requirements remain in effect.
---

## Disclaimer
VIctory Cycle VI is an independent experimental compatibility research project.
It is not affiliated with or endorsed by Rockstar Games, Take-Two Interactive, Microsoft, AMD, NVIDIA or Intel.
This repository does not distribute proprietary game files, game executables, encryption keys or unauthorized SDK materials.
Use only authorized test content.
Performance, stability and compatibility are not guaranteed YET.
