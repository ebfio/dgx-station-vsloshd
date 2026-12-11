# 02 — Static-Only Worker Reversal (`vsloshd`)

Static analysis of `/usr/bin/vsloshd` (`51,092 B`, ARM A32, stripped, SHA-256 `b9cfc996cb54fcf2606e0d01238193fd412b10ab4fab3e42e7808550be1e0226`) built from a single translation unit (`galaxy-powercapping/git/src/main.cpp`).

## Headline Finding: No Dynamic Reallocation Loop Exists in `S4290011T0.i08`

Despite documentation describing a 500 ms dynamic power-sloshing algorithm shifting power in 50 W steps based on live telemetry, **this binary is 100% static-only**:

1. **Live power-draw reader is dead code:** The device implementation vtable contains a `readDraw` method at slot `+0x8` (`0x5918`), which performs a D-Bus `Properties.Get` on `xyz.openbmc_project.Sensor.Value` (`RTX_0_Power` / `GPU_0_Module_Power_0`). **It has zero live call sites anywhere in the binary** (all apparent indirect calls to vtable `+0x8` in disassembly are C++ `std::exception::what()` calls inside `catch` handlers).
2. **Zero reallocation math or constants:** There is no 50 W threshold, no 50 W step size, no 500 ms timer, no `cap - draw` headroom calculation, no `1600 - X` dynamic budget shift, and no `Static`/`Dynamic` mode switch anywhere in the image.
3. **Targets are set once at connect time:** Device target-cap fields are written only in three places: constructor initialization (zero), per-device connect (`0x6828`, applying the static tier table), and the no-RTX path (`1600 W`).
4. **Once-per-second loop is pure drift enforcement:** Each iteration sleeps `1 s` (`nanosleep64` wrapper with `{1, 0}`), reads back the active cap on each connected device, and re-applies the fixed target if it drifted.

## D-Bus Surface Is Read-Only at the Vtable Level

Inspecting the `sdbusplus` property tables in `.data.rel.ro` (`0xbbb8`) confirms there is no runtime D-Bus write path:

| `.data.rel.ro` Row | Property Name | Getter | Setter Slot |
|---|---|---|---|
| `0xbcd0` | `RTXPowerCapWatts` | `0x4300` (reads field `+0x28`) | `NULL` |
| `0xbcf0` | `GB110TmpPowerCapWatts` | `0x4320` (reads field `+0xb8`) | `NULL` |

Both properties are pure getters flagged `emits-change` only; no `SloshingMode`, `SloshingThreshold`, or `SloshingStep` properties exist in this firmware build.

## Recovered Runtime Object Layout

### `Context` Object (Worker `r4`)

| Offset | Role |
|---|---|
| `+0x00` | Atomic shutdown/enable flag |
| `+0x08` | RTX `Device` object |
| `+0x98` (`+152`) | GB110 (`GB110_TMP`) `Device` object |
| `+0xb4` | Computed GB110 target cap (written by `calcGb110Cap` or no-RTX `1600 W` path) |

### `Device` Object (RTX & GB110)

| Offset | Role |
|---|---|
| `+0x18` | Pointer to backend impl (`NsmPowerCappingImpl` for GB110; SMBPBI impl for RTX) |
| `+0x1c` | Target / expected power cap (W) |
| `+0x20` | Last applied / last read cap (W) |
| `+0x24` | `MinPowerCapValue` policy (W) |
| `+0x28` | `MaxPowerCapValue` policy (W) |
| `+0x2c` | Connected flag |
| `+0x30` | Previously-connected flag (first-connect vs reconnect logging) |
| `+0x78` | Drift-revert state flag |

### Backend Implementation Vtable

| Vtable Offset | Address | Role |
|---|---|---|
| `+0x8` | `0x5918` (shared) | `readDraw()` — reads `xyz.openbmc_project.Sensor.Value`; **unused / dead code** |
| `+0xc` | `0x5eb4` (Nsm) / `0x7a00` (SMBPBI) | `setCap()` — writes `Control.Power.Cap` |
| `+0x10` | `0x60fc` (shared) | `readCap()` — reads current `Control.Power.Cap` |

## Worker Thread Lifecycle (`workerThread`, entry `0x8438`)

1. **Host-power gate (`0x8200`):** Polls `xyz.openbmc_project.State.Host` on `/xyz/openbmc_project/state/host0` every `1 s` until the host OS is powered on.
2. **RTX presence check (`0x8594–0x8878`):** Queries `com.Nvidia.SMBPBI` at `/com/nvidia/rtx/presence`:
   - Retries on `ServiceUnknown`.
   - If value `!= "Present"`: logs `"RTX card not present; GB110-TMP target=1600W"` and writes `1600` to `Context+0xb4`.
   - If value `== "Present"`: proceeds into the enforcement loop in fixed order: **RTX device first, GB110 device second**.
3. **Per-device connect (`0x6828`):**
   - Connects RTX first: reads `MaxPowerCapValue` and `MinPowerCapValue` from `smbpbid`, invokes `calcGb110Cap(rtx_dev, max_policy_str)` which stores the tiered GB110 cap into `Context+0xb4` **and returns the card's rating (`r0`) as the RTX target (`Device+0x1c`)**.
   - Connects GB110 second: reads `[Context+0xb4]` via getter `0x316c` (defaulting to `1600 W` if `0`) and stores it as GB110's target (`Device+0x1c`).
   - Calls `applyCap` (`0x5284`) on each newly connected device (with retry backoff `{1, 3, 5, 8, 10}` s on `WriteFailure`).
4. **1-second drift enforcement (`enforce`, `0x4d48`):**
   - Calls `impl->readCap()` (`+0x10`) for each connected device.
   - If `actual != expected` (`Device+0x1c`): logs `"{NAME}: Cap is {ACTUAL}W, reverting to {EXPECTED}W"` and writes `expected` back via `impl->setCap()`.
   - Sleeps `1 s` and repeats. On host power-off or D-Bus service loss, tears down both device objects and returns to step 1.

## Documentation vs. Firmware Summary

| Published Guide ("Dynamic Mode") | Observed in `S4290011T0.i08` |
|---|---|
| 500 ms dynamic reallocation cycle | 1,000 ms static drift-check cycle |
| Reads live power draw of RTX + GB110 | `readDraw` exists in vtable but is never called |
| 50 W threshold / 50 W step | Absent from binary |
| Shifts unused budget dynamically | No shifting code exists |
| Static mode: "reverts external cap changes once per second" | Exact behavior implemented unconditionally |
