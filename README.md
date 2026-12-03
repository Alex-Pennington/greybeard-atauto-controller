# Greybeard AT-AUTO controller

Documentation-first external supervisory controller for the legacy Palstar AT-AUTO stepper-driven HF tuner with Kessler Engineering firmware, early hardware (2006 generation). Not the Palstar HF-AUTO. Exact installed firmware, bootloader, inductor variant and optional QRO keyline retrofit remain unverified. Preserve existing firmware.

Host-first architecture: Ubuntu/Python reference model and native serial codec, optional independent Nano-based instrumentation/interlock later. No replacement motor controller, firmware update, radio control, or physical connection authorized in M1. All RF permission outputs are simulation-only. Never initiate RF or automatically recover a fault.

Start with [AGENTS](AGENTS.md), [HANDOFF](HANDOFF.md), [specification](docs/SPECIFICATION.md), [hardware](docs/HARDWARE.md), [native protocol](docs/NATIVE_PROTOCOL.md), [supervisor protocol](docs/PROTOCOL.md), [integration](docs/INTEGRATION.md), [roadmap](docs/ROADMAP.md), [verification](docs/VERIFICATION.md), [risks](docs/RISKS.md), [decisions](docs/DECISIONS.md), [references](docs/REFERENCES.md) and [bench record](docs/BENCH_RECORD.md).

Status 2026-12-03: M0 draft for owner review. No implementation or physical tests yet. Public repository: exclude serial numbers, private station profiles, frequencies, communications content and proprietary firmware. License selection pending.
