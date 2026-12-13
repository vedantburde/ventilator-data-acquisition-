# System architecture

## Logical layers

1. **Serial transport** — opens and manages the authorized serial connection.
2. **Device protocol** — device-specific framing and message handling.
3. **Parser and validation** — converts received messages into typed values with units and validity metadata.
4. **Edge application** — timestamps, buffers, and routes validated data.
5. **Cloud transport** — sends approved data over an authenticated, encrypted connection.
6. **Cloud application** — ingests, stores, and visualizes data.

## Design rule

Do not mix device-specific protocol assumptions into the generic serial transport or cloud layers. GE CARESCAPE R860 and Hamilton C3 must have independent device modules.

## Data model (initial proposal)

A normalized observation may contain:
- `device_id` — pseudonymous identifier, not a patient identifier
- `device_model`
- `parameter`
- `value`
- `unit`
- `device_timestamp` (when available)
- `gateway_timestamp`
- `quality` / `validity`
- `source_message_type`

The schema must be refined against verified device output. Do not invent parameter availability or units.
