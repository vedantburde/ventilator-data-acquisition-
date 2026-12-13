# Ventilator Data Acquisition

An engineering project exploring multi-vendor ventilator data acquisition, serial communication, protocol emulation, Linux-based edge computing, and cloud monitoring.

## Project scope

The initial target platforms are:

- **GE CARESCAPE R860** — RS-232 communication and Datex-Ohmeda COM protocol study. A basic software emulator has been developed for learning and bench testing; real-device interoperability is not yet claimed.
- **Hamilton C3** — investigation of the RS-232 interface and the device's documented/authorized communication method. Implementation status: research in progress.
- **Linux-based SBC** — intended edge platform for serial acquisition, parsing, buffering, and forwarding data to cloud services.
- **Cloud monitoring** — planned services for ingestion, storage, visualization, and remote access.

## Current status

| Component | Status |
|---|---|
| Datex-Ohmeda COM emulator | Initial basic emulator developed; further testing required |
| GE CARESCAPE R860 real-device acquisition | Pending controlled verification |
| Hamilton C3 communication | Research in progress |
| Linux SBC integration | Planned |
| Cloud ingestion and dashboard | Planned |

Update this table as features are implemented and tested. Do not describe planned functionality as completed.

## Proposed architecture

```text
GE CARESCAPE R860 ─┐
                   ├─ RS-232 ─> Linux SBC / Edge Gateway
Hamilton C3 ──────┘                    |
                                       v
                               Data validation
                               and parsing
                                       |
                                       v
                                Secure transport
                                       |
                                       v
                                Cloud services
                             ingestion / storage /
                                  dashboard
```

The actual interface, protocol, data fields, and supported capabilities must be verified against manufacturer documentation and authorized bench testing for each device.

## Repository layout

```text
ventilator-data-acquisition/
├── docs/                 # Architecture, setup, protocol notes
├── ventilators/
│   ├── ge_carescape_r860/
│   │   └── datex_ohmeda_com/
│   └── hamilton_c3/
├── emulator/
│   └── datex_ohmeda/
├── edge/
│   └── linux_sbc/
├── cloud/
│   ├── ingestion/
│   ├── api/
│   └── dashboard/
├── tests/
└── examples/
```

## Development principles

1. Keep each manufacturer's implementation isolated in its own module.
2. Separate serial transport, protocol framing, parsing, validation, and cloud transport.
3. Use synthetic or de-identified test data in examples and automated tests.
4. Log connection state and parsing errors without recording patient-identifiable information.
5. Do not send commands that change ventilator settings or affect therapy.
6. Test first with an emulator or isolated bench setup, never on a patient-connected device.
7. Treat all data as unverified until validated against authoritative device documentation and controlled tests.

## Safety and intended use

This repository is for research, software development, and engineering evaluation only. It is **not a medical device**, is not intended for diagnosis, treatment, alarms, or clinical decision-making, and must not be used to control ventilator operation.

Never experiment on a patient-connected ventilator. Use an approved test setup and obtain the required institutional and manufacturer permissions. Do not commit patient data, hospital records, credentials, proprietary manuals, or confidential protocol material.

## Getting started

The implementation language and build system will be selected to match the existing emulator and target Linux SBC. See [`docs/DEVELOPMENT_PLAN.md`](docs/DEVELOPMENT_PLAN.md) for the initial work plan.

## Contributing

Contributions should include a clear description, reproducible test steps, and evidence that no patient-identifiable or confidential information is included. See [`CONTRIBUTING.md`](CONTRIBUTING.md).
