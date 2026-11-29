# Usage, device profiles and options

[English](usage.md) · [한국어](usage.ko.md) · [README](../README.md)

Detailed information preserved from the original README. CLWM-B06 hardware observations are historical project records, not new physical testing during standards adoption. See the corrections below for current profile limitations.

## Supported Devices

| Device | Type Identifier | Features | Supported Platforms |
|---|---|---|---|
| **Window Opener** (창문 오프너) | `d_type = 5`, `CLWM*` or recognized window name | Target position (0~100%), stop, battery, real-time movement streaming | `cover`, `sensor`, `binary_sensor`, `button` |
| **PushMini (New)** (신형 푸시미니) | `d_type = 1` | On/Off toggle (`dp0`), battery (`dp10`), restart, factory reset | `switch`, `sensor`, `binary_sensor`, `button` |
| **PushMini (Legacy)** (구형 푸시미니) | `d_type = 1` + legacy condition | Action / Setting bitfields, restart, factory reset; no battery DP | `switch`, `sensor`, `binary_sensor`, `button` |
| **SwitchMini** (스위치미니) | `CLSM*` or recognized switch name after PushMini/window matching | Single-channel on/off (`dp0`); battery; two- and three-channel configurations unverified | `switch`, `sensor`, `binary_sensor`, `button` |
| **HubMini** (허브미니) | `CLHMP*` or `d_type = 2` | External gateway for other platforms — **Not needed** in HA | *Explicitly rejected* (HA connects directly via BLE) |

---

## Key Features

- **100% Local GATT Control**: Fast and direct Bluetooth GATT transactions without account login or cloud dependencies.
- **On-demand Sessions with Idle Disconnect**: Establishes connection on demand and automatically disconnects after 30 seconds of inactivity to free the BLE slot for the official app and conserve battery.
- **Faithful Position Reporting**: The reported position matches the official app exactly — no assumed rounding at the endpoints. (An earlier version snapped near-end values to 0%/100%; real hardware testing showed a fully-open reading of 97% that the vendor app itself does not round, so the snapping was removed.)
- **Active Streaming Movement Tracking**: Uses `REPORT_DPS` (opcode 24) live push packets to track moving state smoothly without excessive polling.
- **Command Coalescing**: Consecutive commands sent during connection setup or in-flight execution automatically overwrite older pending commands so only the latest intended state is dispatched to the motor.
- **Slot Exhaustion Recovery**: Automatically handles stale connections and single-slot limitations with retry and recovery logic.
- **Error Diagnostics**: Diagnostic sensors **Last Failure** (timestamp; its attributes show the failed stage, a likely cause, the radio/proxy used and per-stage timings and the error text), **Error Count** and **Connection Duration**. Status polls that fail only because the device is out of range are not counted.

---

## Installation

### Via HACS (Recommended)

1. Open **HACS** in Home Assistant.
2. Search for **MiniBig** in the default integration catalog and click **Download**.
3. Restart Home Assistant.

### Requirements

- Home Assistant **2025.8.0** or newer (HA 2025.8 uses Python 3.13; current HA can require a newer Python).
- A Bluetooth adapter or ESPHome Bluetooth proxy in range of the device. The `blesession` library is installed automatically by Home Assistant.

### Manual Installation

1. Copy the `custom_components/minibig` folder into your Home Assistant `<config_dir>/custom_components/` directory.
2. Restart Home Assistant.

---

## Configuration

When a MiniBig device is powered on nearby, Home Assistant Bluetooth will automatically discover it. Click **Configure** on the notification to add it.

### Options

In the integration device settings, click **Configure** to adjust:

- **Keep Connected** (`keep_connected`): Keeps a persistent BLE connection.
  > **Note**: Enabling this prevents the official smartphone app from connecting and increases device battery drain. Default is **Disabled**.
- **Polling Interval** (`poll_interval_min`): Background status polling interval in minutes (default: 30m, set to `0` to disable periodic polling). Polling is skipped while the device is actively moving.
- **Connection Retry Attempts** (`retry_count`): Number of BLE connection attempts upon initial failure (default: 3).
- **Custom DP IDs**: Option to inject custom `power_dp_id` or `position_dp_id` for unconfirmed hardware variants or testing.

---

## Verified DP Mapping

Confirmed on real hardware (a CLWM-B06 window opener) by isolating each operation
and comparing `READ_DPS` dumps before and after:

| DP ID | Function | Status |
|---|---|---|
| `0` | Position (window opener) / power (PushMini, SwitchMini) | ✅ Confirmed — matches the official app exactly, including a non-round "fully open" reading |
| `3` | Stop (also usable for passive position polling without movement) | ✅ Confirmed |
| `10` | Battery percentage | ✅ Confirmed |

The window position/stop observations above apply to the historical CLWM-B06 record. Separately, user hardware testing confirmed SwitchMini with one enabled channel: writing DP 0 = 1 turns it on and DP 0 = 0 turns it off, including through the HA switch. Reported DP 0, 1, and 2 changed together in that configuration; this does not establish independent channel mappings. The integration exposes one switch using DP 0 by default, with no power DP override required. Existing explicit overrides still take precedence. Two- and three-channel configurations are unverified and independent multi-channel control is not implemented.

These three cover everything this integration controls or reports — day-to-day
operation needs nothing beyond them. A handful of other DP IDs exist on the tested
unit but only change during the vendor app's one-time setup wizard (mount type,
opening direction, travel-limit calibration). They are not exposed by this
integration: they're set once at installation and have no use during normal
operation, so identifying them wasn't worth the disruptive re-setup testing it would
take. See [`docs/BLE_PROTOCOL.md`](BLE_PROTOCOL.md#42-modern-dp-data-point-triplet-format)
for details, or use `minibig.send_raw` below if you want to explore further yourself.

---

## Discovering Custom or Unknown DP IDs

To discover active DP IDs on newer or unlisted device variants:

1. Call the `minibig.send_raw` service from **Developer Tools -> Actions**:
   ```yaml
   action: minibig.send_raw
   data:
     device_id: <YOUR_DEVICE_ID>
     method: 43 # 43 is READ_DPS
     payload: ""
   ```
2. Listen for the `minibig_raw_response` event under **Developer Tools -> Events**. Logs are not the raw-response API; sanitize events before sharing.
3. The response contains repeated `[dpId (1 byte)][value (2 bytes BE)]` triplets showing all active DPs on the device.

---

## Technical Documentation

- [BLE Protocol Specification](BLE_PROTOCOL.md): Complete technical specification of GATT services, packet layouts, encryption key, and opcodes.
- [Architecture & Design](ARCHITECTURE.md): Component layering, coordinator state flows, and transaction management design.

---

## Debug Logging

To enable verbose protocol debugging, add the following to your `configuration.yaml`:

```yaml
logger:
  default: info
  logs:
    custom_components.minibig: debug
```

---

## License

This project is licensed under the MIT License — see the [LICENSE](../LICENSE) file for details.

## Current profile and option notes

Unknown/generic devices use a diagnostic profile rather than a guessed window control. Model classification follows `minibig_ble/devices.py`, not the broad generic label in older documentation. Initial mounting, opening direction and travel calibration must be completed in the vendor app. The historical CLWM-B06 findings above do not establish mappings for other firmware.

Options also include `cover_device_class` (presentation; default window) and named `dp_overrides`. Some optional button/number/select slots remain unset until the profile has a confirmed DP; select entities additionally need known label-to-raw-value mappings. Never guess calibration/motion DP values. Standard position/power/stop/battery mappings above do not identify every optional operation. Restart/factory reset/raw writes affect real hardware.

The BLE connection client uses the options' retry count, idle disconnection and command coalescing. These are integration behavior, not ESPHome proxy settings. See [troubleshooting](troubleshooting.md) for scan/GATT, slots, app coexistence and privacy.
