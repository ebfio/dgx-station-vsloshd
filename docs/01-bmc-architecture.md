# 01 — OpenBMC Reconnaissance & Enforcement Chain

## Target Platform & Firmware Identity

| Property | Observed Value |
|---|---|
| Platform | NVIDIA DGX Station GB300 (`gb300-galaxy`) |
| OpenBMC Firmware | AMI OpenBMC `GalaxyGB300_OneTree_3.0-1_M6_2`, `VERSION_ID=S4290011T0.i08` |
| Build Layers | `msi-s429` + `meta-ami` + `meta-msi` + `meta-nvidia` |
| Root Filesystem | `overlayfs` (read-only `squashfs` base + persistent `jffs2` upper on `/dev/mtdblock6`) |

## Where `vsloshd` Actually Runs

**Exclusively on the OpenBMC.** On the host Linux OS there is no `vsloshd`, `smbpbid`, `nsmd`, `/etc/default/vsloshd`, or `vsloshd-dash`. The power-capping stack consists of two ARM A32 daemons on the BMC started by `obmc-chassis-poweron@0.target`:

| BMC Systemd Unit | Binary | D-Bus Service | Started By |
|---|---|---|---|
| `vsloshd.service` | `/usr/bin/vsloshd` (`51,092 B`) | `com.nvidia.PowerSloshing` | `obmc-chassis-poweron@0.target` |
| `smbpbid.service` | `/usr/bin/smbpbid` (`92,308 B`) | `com.Nvidia.SMBPBI` | `obmc-chassis-poweron@0.target` |

- Unit definitions reside at `/usr/lib/systemd/system/vsloshd.service` and `/usr/lib/systemd/system/smbpbid.service`.
- `/etc/default/vsloshd` on the BMC contains **only a comment**. Scanning `/usr/bin/vsloshd` confirms **zero `VSLOSHD_*` strings** exist in the binary — none of the documented environment tunables (threshold, step, interval, mode) are implemented in this build.
- `/etc/default/smbpbid` defines only `VSLOSHD_SMBPBI_TRACE=0` (sideband trace disabled).

## Redfish Surface Map

Inspecting the BMC Redfish endpoints explains why PSU upgrades are invisible to firmware:

- **Exposed & live power telemetry:**
  - `Chassis_0_TotalModule_Power_0`, `Chassis_0_TotalGPU_Power_0`, `GPU_0_Module_Power_0`, `GPU_0_Power_0`, `GPU_0_Voltage_0`, `GPU_0_TLIMIT`.
- **Exposed controllable resource:**
  - `Controls/TotalGPU_Power_0` (`PhysicalContext=GPU`): `AllowableMin=200`, `AllowableMax=1300`, `SetPoint=1300`, `DefaultSetPoint=1300`, `ControlMode=Override` — this corresponds to the GPU-die cap visible via `nvidia-smi` on the host (`1,300 W` GPU die / `1,600 W` GB110 module).
- **NOT exposed / empty:**
  - `PowerSubsystem/PowerSupplies` is **empty (`Members@odata.count: 0`)** — the BMC does not enumerate installed PSUs at all.
  - `PCIeSlots.Slots` is an empty array.
  - Classic `Chassis/*/Power` schema is not implemented; `EnvironmentMetrics` endpoints expose only `Id`/`Name`.
  - Chassis FRU records list board part numbers only (`P3809`, `P3830_C02`), with no PSU inventory objects.

## Live State Observations (Empty Secondary Slot)

With no card installed in the secondary PCIe slot:

- **D-Bus (`busctl introspect com.nvidia.PowerSloshing /com/nvidia/PowerSloshing`):**
  - `GB110TmpPowerCapWatts = 1600` (read-only, `emits-change`)
  - `RTXPowerCapWatts = 0` (read-only, `emits-change`)
- **BMC journal at host power-on:**
  - `smbpbid`: `RTX: No card detected after 60s — marking NotPresent`
  - `vsloshd`: `GB110_TMP: Connected; target=1600W min=200W max=1600W`
  - `vsloshd`: `GB110_TMP: Setting power cap to 1600W (will retry on WriteFailure)...`

## End-to-End Enforcement Chain

```text
Secondary PCIe GPU installed
  └─ smbpbid (/usr/bin/smbpbid, com.Nvidia.SMBPBI)
       • Enumerates card over I2C SMBPBI sideband (/dev/i2c-14) at host power-on
       • Reads card VBIOS policy [min, max] via ReadPowerLimitPolicy (or PCIe ID fallback; unknown -> 600 W)
       • Publishes /com/nvidia/rtx/presence, RTX_0_Power sensor, and
         /xyz/openbmc_project/control/power/RTX_0 (Control.Power.Cap)
  └─ vsloshd (/usr/bin/vsloshd, com.nvidia.PowerSloshing)
       • Reads RTX published max from smbpbid at connect time
       • Computes static GB110 target from compiled tier table (1600 / 1250 / 950 W)
       • Enforces Control.Power.Cap on both:
           - /xyz/openbmc_project/control/power/RTX_0
           - /xyz/openbmc_project/inventory/system/chassis/power/control/ProcessorModule_0
       • Loops every 1 s reading caps back and reverting any external cap drift
  └─ Platform Power Control / PDN
       • Hardware enforcement path (also surfaced via Redfish Controls)
```

## Persistence Across Reboots

Because the OpenBMC root filesystem mounts `overlayfs` with a persistent `jffs2` upper layer (`/dev/mtdblock6`) over the read-only `squashfs` base, writing a patched `/usr/bin/vsloshd` or masking `vsloshd.service` persists across BMC reboots until a full BMC firmware reflash restores the base image.
