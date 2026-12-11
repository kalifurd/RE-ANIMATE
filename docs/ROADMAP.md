# Research roadmap

## Gate 0 — Inventory
Identify exact device revision, CPU, RAM, storage, toolchain, firmware recovery path and licensing. No irreversible changes.

## Gate 1 — ESP32
Select an ESP32-S3 with known PSRAM capacity. Run a deterministic sensor classifier baseline, then a small quantized model. Compare accuracy, peak RAM, flash usage, latency and power. Test offline on physical hardware.

## Gate 2 — PlayStation 2
Use PS2SDK and PCSX2 to prototype a native ELF. Start with a tiny classifier or fixed-task token model; measure memory and latency. Investigate vector units only after scalar correctness. Validate on owned hardware with reversible homebrew loading. Investigate PS2LLM as prior art; verify its license and claims before reuse.

## Gate 3 — iPod
Identify exact generation and firmware support. Investigate Rockbox where supported. Start with a local metadata-based music organizer; test whether a tiny classifier is worthwhile. No assumption that all Nano generations are supported.

## Gate 4 — Reproducibility
Publish build steps, model hashes, test fixtures, results and limitations. Label native, host-assisted or peripheral execution. Require a useful task improvement over baseline before calling a device enhanced.
