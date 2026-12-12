# 04 — Patch Profiles, Rollback, Persistence & Electrical Safety

Because `S4290011T0.i08` has no dynamic reallocation loop to disable, unlocking power budget comes down to **which static allocation you want `vsloshd` to set and enforce**, and **whether your chassis power supply can safely deliver it**.

---

## Electrical & Thermal Safety Constraints

- **Stock internal PSU = 1,600 W ceiling (plus chassis PDN, cooling, and 120 V AC mains limits).**
- **Never apply the 1,600 W GB110 unlock with a secondary >300 W card drawing from the internal PSU:** `1,600 W GB110 + 600 W RTX = 2,200 W` combined will trip PSU over-current protection (OCP) or a 120 V branch breaker under concurrent load.
- **External PSU requirements for the 1,600 W unlock:**
  - The secondary GPU can still pull **up to 75 W directly from the PCIe slot** on the DGX Station board.
  - The external 12 V supply must be **power-sequenced with the host PSU and share a common ground** (e.g., an Add2PSU `PS_ON#` relay) so it never backfeeds an unpowered motherboard.

---

## Option Comparison

| Scenario | Recommended Lever | GB110 Cap | RTX Cap | Combined Station Draw | Stock PSU Safe? |
|---|---|---|---|---|---|
| 600 W RTX on **stock PSU** | **Profile A — 300 W Clamp Patch** | **1,250 W** | **300 W** (held by `vsloshd`) | 1,550 W | **Yes** |
| 300 W Max-Q (`0x2BB4`) on **stock PSU** | **Zero-patch (stock firmware)** | **1,250 W** | **300 W** (native) | 1,550 W | **Yes** |
| Secondary GPU on **external/upgraded PSU** | **Profile B — 1,600 W Unlock Patch** | **1,600 W** | Card PMU / external PSU | ≤ 1,600 W + PCIe slot (≤ 75 W) | **No — external/upgraded PSU only** |

---

## Byte-Exact Patch Specifications (`S4290011T0.i08`)

Both patches apply strictly to stock `/usr/bin/vsloshd` (`51,092 B`, SHA-256 `b9cfc996cb54fcf2606e0d01238193fd412b10ab4fab3e42e7808550be1e0226`) where file offsets equal virtual addresses (`VMA == file offset`). Both have been verified byte-exact via ARM A32 re-disassembly (`llvm-objdump`), and bypassing `vsloshd` (masking and patching) has been verified live on DGX Station GB300 hardware.

### Profile A — Stock-PSU-Safe 300 W Clamp (1 instruction, 4 bytes)

Because `calcGb110Cap` loads `r3 = 1250` (`0x680C`), loads `r1 = 950` (`0x6810`), and only overrides `r3` with `r1` when `rating > 300` at `0x6814` (`movhi r3, r1`) while returning `r0` (`rating`) as the RTX target, replacing the single conditional instruction at `0x6814` with `movhi r0, #300` simultaneously achieves two things:

1. Leaves `r3 = 1250 W` intact for `Context+0xb4` (GB110 target cap).
2. Clamps the returned `r0` to `300 W` when `rating > 300` (RTX target cap).

| File Offset | Original (Little-Endian) | Patched (Little-Endian) | ARM A32 Instruction Change |
|---|---|---|---|
| `0x6814` | `01 30 a0 81` (`0x81a03001`) | `4b 0f a0 83` (`0x83a00f4b`) | `movhi r3, r1` → `movhi r0, #300` |

- **Resulting SHA-256:** `6b6d1756ef9607e8fef5d0fd71b25fac3acff729491052a371f630d38094881f`
- **Behavior by card class:**
  - `rating > 300 W` (e.g., 600 W Workstation): **1,250 W GB110 + 300 W RTX** (sum `1,550 W`, both sides held by `vsloshd`'s 1-second loop — no `-pl` fight).
  - `76–300 W`, `≤ 75 W`, and no-card paths: **100% unchanged stock behavior**.

### Profile B — Full 1,600 W GB110 Unlock (2 instructions, 4 bytes — External/Upgraded PSU Only)

Replaces the `1250 W` (`0x4e2`) and `950 W` (`0x3b6`) 12-bit `movw` immediates with `1600 W` (`0x640`), keeping the exact ARM A32 `movw` opcode encoding:

| File Offset | Original Bytes | Patched Bytes | ARM A32 Instruction Change |
|---|---|---|---|
| `0x680C` | `e2 34` | `40 36` | `movw r3, #0x4e2` (1250) → `movw r3, #0x640` (1600) |
| `0x6810` | `b6 13` | `40 16` | `movw r1, #0x3b6` (950) → `movw r1, #0x640` (1600) |

- **Resulting SHA-256:** `99e93da722bd9f642761d23822fc6a313c66f10d9865bcb9f47661a4c716bf76`
- **Behavior:** Every detected card rating maps to a **1,600 W GB110 target**. Does not alter the RTX card's own cap (`smbpbid` still governs the secondary card).

### Why Service Masking Alone Is Less Clean Than Patching

Masking `vsloshd.service` stops the daemon from clamping GB110 to 950 W (and was verified working live), leaving hardware controls at their platform defaults (`TotalGPU_Power_0` `DefaultSetPoint = 1300 W` GPU die / `1600 W` module). However, masking disables all BMC-side cap enforcement on the secondary RTX card as well — making Profile A (Clamp 300 W) strictly safer on a stock PSU, and Profile B cleaner when you want explicit 1,600 W GB110 enforcement logged in the BMC journal and reflected on D-Bus.

---

## Persistence, Verification & Rollback Notes

- **Persistence:** On OpenBMC `overlayfs`, modifying `/usr/bin/vsloshd` copies it up to persistent `jffs2` (`/dev/mtdblock6`) and survives BMC reboots until a BMC firmware reflash.
- **Activation:** `vsloshd.service` runs under `obmc-chassis-poweron@0.target` and caches policy at host power-on; changes take effect on restart / next host power cycle.
- **Verification after deployment:**
  - `journalctl -u vsloshd` shows the intended `GB110_TMP: Connected; target=<1250|1600>W` and `RTX` target lines.
  - `busctl introspect com.nvidia.PowerSloshing /com/nvidia/PowerSloshing` reports the expected `GB110TmpPowerCapWatts` and `RTXPowerCapWatts`.
- **Clean rollback:** Always retain a hash-verified backup of stock `/usr/bin/vsloshd` (`b9cfc996...e1e0226`), or remove the `jffs2` overlay copy-up and power-cycle the BMC/host to revert byte-for-byte to the read-only `squashfs` original.

---

## Clean-Room Implementation — Coming Soon

Rather than relying on firmware-version-specific binary patches against the stock `/usr/bin/vsloshd` ELF, a standalone, clean-room MIT-licensed OpenBMC replacement daemon written from scratch against standard `xyz.openbmc_project.Control.Power.Cap` and `xyz.openbmc_project.Sensor.Value` D-Bus interfaces is **coming soon** in a dedicated repository:

1. **Configurable system budget** (`VSLOSHD_TOTAL_BUDGET_W`) instead of hardcoded 1,600 W immediates, supporting both the stock internal PSU and external/upgraded PSUs cleanly.
2. **Four explicit operating modes:**
   - `cap-honoring` (default): honors the add-in card's actual enforced power limit (including host-side `nvidia-smi -pl` caps) and allocates residual budget to GB110 with zero 1 Hz OCP race.
   - `dynamic` (opt-in): real-time power reallocation with fast-attack/slow-release EMA, explicit transient headroom, hysteresis, and cut-before-raise write ordering.
   - `static`: conservative fixed-budget fallback.
   - `passthrough`: full GB110 ceiling for external/upgraded PSUs (gated behind an explicit opt-in flag).
3. **Fail-safe telemetry guard:** automatically falls back to a conservative static cap if `smbpbid` sensors go stale or drop out (never failing open).
4. **Shadow `--dry-run` mode:** connects read-only to live OpenBMC sensors and logs exact computed transitions without issuing any `Control.Power.Cap` writes, enabling safe verification alongside stock firmware before cutover.
