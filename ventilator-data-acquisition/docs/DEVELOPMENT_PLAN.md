# Development plan

## Phase 1 — Establish the baseline
- Bring the existing Datex-Ohmeda COM emulator into this repository.
- Record its language, dependencies, supported message/frame types, and current test results.
- Add synthetic test fixtures and repeatable tests.
- Document what has and has not been verified.

## Phase 2 — Separate protocol and transport layers
- Define a serial transport interface independently of any one ventilator.
- Keep device-specific framing and parsing in separate modules.
- Add timeouts, reconnect handling, bounded buffers, and structured error reporting.
- Do not implement therapy-control or configuration-changing commands.

## Phase 3 — Linux edge gateway
- Select the target Linux SBC and serial adapter/electrical interface based on manufacturer documentation.
- Implement acquisition, validation, local buffering, and health/status reporting.
- Keep cloud credentials outside source control.

## Phase 4 — Hamilton C3 research
- Identify the authorized communication specification and supported data output.
- Document the verified physical interface, serial settings, message format, and limitations before implementing a parser.
- Do not infer protocol details from another manufacturer's device.

## Phase 5 — Cloud monitoring
- Define a minimal data schema using synthetic data first.
- Add authenticated ingestion, encrypted transport, storage, and a dashboard.
- Include timestamps, source device, units, quality/validity flags, and connection status.
- Add retention and access controls appropriate to the deployment environment.

## Verification gates
- Emulator tests pass.
- Parser tests pass against synthetic fixtures.
- Serial tests pass on an isolated bench setup.
- Real-device compatibility is documented only after authorized, controlled verification.
- Cloud ingestion is tested with synthetic data before any approved real-device data is used.
