# NVIDIA DGX Station GB300 — `vsloshd` & `smbpbid` Power-Sloshing Analysis

Independent reverse-engineering notes and live OpenBMC verification for **NVIDIA DGX Station GB300** (`gb300-galaxy`, AMI OpenBMC firmware `GalaxyGB300_OneTree_3.0-1_M6_2`, `VERSION_ID=S4290011T0.i08`), documenting why installing a secondary high-wattage GPU (such as an RTX PRO 6000 Workstation) pins the GB110 module to **950 W**, why upgrading the PSU alone has no effect, and how the BMC enforcement daemon actually works.

> **Patching & Unlock Tool — Coming Soon:**
> This repository currently publishes the technical findings, firmware architecture analysis, and byte-exact patch specifications for `S4290011T0.i08`. A clean-room CLI tool to inspect your BMC build, verify stock binary SHA-256 fingerprints, back up the original daemon, apply either patch profile (stock-PSU 300 W clamp or external/upgraded-PSU 1,600 W unlock), roll back cleanly, and verify live D-Bus/journal state is **coming soon**.

> **Zero Proprietary Binaries:**
> This repository contains **only** original analysis, diagrams, Redfish/D-Bus observations, SHA-256 verification fingerprints, and clean-room documentation. No NVIDIA firmware images, ELF binaries, or disassembly dumps are distributed here.

---

## ⚠️ Electrical & Hardware Safety Warning

Read this before modifying anything on the chassis power-capping path:

- **Do NOT apply the 1,600 W GB110 unlock with a secondary >300 W GPU powered from the stock internal 1,600 W PSU.** A 1,600 W GB110 + 600 W secondary GPU = **2,200 W combined**, exceeding the internal supply, motherboard PDN/cooling envelope, and standard 120 V AC circuits (PSU OCP / breaker hazard).
- If you want to run a 600 W secondary GPU on the **stock internal PSU**, use the **300 W Clamp profile** (**1,250 W GB110 + 300 W RTX = 1,550 W combined** — the exact same power envelope NVIDIA ships natively for the 300 W RTX PRO 6000 Max-Q SKU) rather than the 1,600 W unlock.
- If powering a secondary GPU from an **external PSU**, note that the card can still draw **up to 75 W from the PCIe slot**, and the external 12 V supply must be **power-sequenced with a shared common ground** (e.g., an Add2PSU `PS_ON#` relay) so it never backfeeds a powered-off motherboard.

---

## Executive Summary (Firmware `S4290011T0.i08`)

Both static analysis (verified by re-disassembly) and live testing on DGX Station GB300 OpenBMC hardware (masking and binary patching) confirm six key behaviors that diverge sharply from the published dynamic power-sloshing documentation:

| Topic | Published Guide ("Dynamic Mode") | Actual Shipped Firmware (`S4290011T0.i08`) |
|---|---|---|
| **Where `vsloshd` runs** | Mentions host-side `/etc/default/vsloshd` tunables | **OpenBMC only** (`/usr/bin/vsloshd`, ARM A32). Nothing on host OS. |
| **Dynamic reallocation loop** | 50 W steps every 500 ms based on live draw | **Does not exist.** This build is **100% static-only**; no mode switch exists. |
| **Live power draw reader** | Reads live RTX + GB110 power every cycle | `readDraw` (`Sensor.Value` getter at vtable `+0x8`) is **dead code with zero call sites**. |
| **Runtime tunables** | `VSLOSHD_*` env vars & D-Bus properties | `/etc/default/vsloshd` is comment-only; **zero `VSLOSHD_*` strings** in binary; D-Bus cap properties have **null setter slots** (read-only). |
| **PSU awareness** | Combined 1,600 W system budget | **Hardcoded ARM immediates.** Redfish `PowerSubsystem/PowerSupplies` is **empty** (`Members@odata.count: 0`); swapping PSUs changes nothing. |
| **Enforcement loop** | Dynamic budget shifting | Runs every **1 second** solely to read back caps and **revert external drift** (including `nvidia-smi -pl` overrides). |

### Allocation Table Enforced by `vsloshd` + `smbpbid`

At host power-on, `smbpbid` enumerates the secondary PCIe slot over I2C SMBPBI (`/dev/i2c-14`), reads the card's VBIOS power-limit policy (`ReadPowerLimitPolicy`, falling back to a 4-entry PCIe device-ID table; unknown PCIe IDs default to **600 W**), and caches it for the boot. `vsloshd` feeds that published maximum into `calcGb110Cap` (`0x67c8–0x6824`):

| Secondary Card Published Max | RTX Enforced Target | GB110 Module Cap | Combined Enforced Sum |
|---|---|---|---|
| No RTX detected | — | **1,600 W** | 1,600 W |
| ≤ 75 W (slot-powered) | Card rating | **1,600 W** | 1,600 W + slot |
| 76–300 W (e.g., `0x2BB4` Max-Q) | Card rating | **1,250 W** | 1,550 W |
| > 300 W (e.g., `0x2BB1` 600 W Workstation) | Card rating | **950 W** | 1,550 W |

Because `ReadPowerLimitPolicy` reports the card's **VBIOS envelope** (not volatile host-side `nvidia-smi -pl` caps, which reset on power cycle before `smbpbid` runs) and `vsloshd`'s 1-second loop actively reverts drift back to the cached target, **host-side `nvidia-smi -pl 300` cannot recover GB110 power budget on a 600 W card**.

---

## Verified Target Fingerprints (`S4290011T0.i08`)

You can check whether your DGX Station GB300 BMC runs the exact build documented here via SSH to OpenBMC (`sha256sum /usr/bin/vsloshd /usr/bin/smbpbid`):

| BMC Path | Size | Architecture | Stock SHA-256 |
|---|---|---|---|
| `/usr/bin/vsloshd` | `51,092 B` | ARM A32 (stripped) | `b9cfc996cb54fcf2606e0d01238193fd412b10ab4fab3e42e7808550be1e0226` |
| `/usr/bin/smbpbid` | `92,308 B` | ARM A32 (stripped) | `87d096d2729592369cacf63744934c8e3a10bd1e4bacac7344924a50f02a2d10` |

---

## Two Patch Profiles (Upcoming CLI Tool)

Both single-instruction / 4-byte patches have been verified by ARM A32 re-disassembly, and bypassing `vsloshd` (both service masking and binary patching) has been verified live on DGX Station GB300 hardware:

1. **Profile A — Stock-PSU-Safe 300 W Clamp (`0x6814`: `movhi r3, r1` → `movhi r0, #300`)**
   - Maps any >300 W card to **1,250 W GB110 + 300 W RTX = 1,550 W** (same total budget as the 300 W Max-Q SKU).
   - `vsloshd` itself holds the 300 W RTX limit every second (zero fight with `nvidia-smi -pl`) while giving the GB110 `+300 W` back.
   - Expected patched SHA-256: `6b6d1756ef9607e8fef5d0fd71b25fac3acff729491052a371f630d38094881f`.
2. **Profile B — Full 1,600 W GB110 Unlock (`0x680C` / `0x6810` → `0x640`, External / Upgraded PSU ONLY)**
   - Replaces the `1250 W` (`0x4e2`) and `950 W` (`0x3b6`) ARM `movw` immediates with `1600 W` (`0x640`), pinning the GB110 module to **1,600 W** regardless of installed secondary card.
   - Expected patched SHA-256: `99e93da722bd9f642761d23822fc6a313c66f10d9865bcb9f47661a4c716bf76`.

---

## Documentation Index

- [01 — OpenBMC Reconnaissance & Enforcement Chain](docs/01-bmc-architecture.md)
- [02 — Static-Only Worker Reversal (`workerThread`, `connect`, `enforce`)](docs/02-static-only-worker.md)
- [03 — Tier Table (`calcGb110Cap`), `smbpbid` Policy Chain & Why `nvidia-smi -pl` Fails](docs/03-tier-table-and-smbpbi.md)
- [04 — Patch Profiles, Rollback, Persistence & Electrical Safety](docs/04-patches-and-safety.md)

## License

Documentation and upcoming clean-room tooling are licensed under the [MIT License](LICENSE).
