# 03 — Tier Table (`calcGb110Cap`), `smbpbid` Policy Chain & Why `nvidia-smi -pl` Fails

## `calcGb110Cap` (`0x67c8–0x6824` in `/usr/bin/vsloshd`)

When `vsloshd` connects to the secondary RTX device, it parses the card's published `MaxPowerCapValue` string to an unsigned integer (`rating_w`) and executes the following exact logic at `0x67c8–0x6824`:

```c
// Reconstructed logic of calcGb110Cap(Device* rtx_dev, const char* max_policy_str)
// File/VMA offsets in /usr/bin/vsloshd (ARM A32): 0x67c8..0x6824
uint32_t calcGb110Cap(Device* rtx_dev, const char* max_policy_str) {
    double d = parse_double(max_policy_str);
    if (isnan(d) || d <= 0.0) {
        return 0;                       // invalid input -> 0 (GB110 getter defaults 0 -> 1600 W)
    }

    uint32_t rating = (uint32_t)d;      // r0: card published max rating (W)
    uint32_t gb110_cap;                 // r3: GB110 module cap (W)

    if (rating <= 75) {                 // 0x67fc: cmp r0, #75
        gb110_cap = 1600;               // 0x6800: movls r3, #1600
    } else if (rating <= 300) {         // 0x6808: cmp r0, #300
        gb110_cap = 1250;               // 0x680c: movw r3, #0x4e2  (1250 W)
    } else {
        gb110_cap = 950;                // 0x6810: movw r1, #0x3b6  (950 W)
                                        // 0x6814: movhi r3, r1
    }

    rtx_dev->ctx->gb110_target_w = gb110_cap;   // 0x6818: str r3, [r2, #0xb4]
    return rating;                              // r0 preserved -> becomes RTX enforced target!
}
```

Two subtle details stand out in the compiled code:

1. **Both caps come from one function call:** `calcGb110Cap` writes `gb110_cap` (`r3`) to `Context+0xb4` as a side effect, **and returns `r0` (`rating`) directly to `connect()`**, which assigns `r0` as the RTX device's enforced target (`Device+0x1c`).
2. **Structural 50 W margin:** For both real high-power bands, `rating + gb110_cap = 1,550 W` (`300 + 1,250 = 1,550 W`, `600 + 950 = 1,550 W`), leaving a 50 W margin below the nominal 1,600 W chassis ceiling.
3. **Only occurrences of `950` and `1250`:** A binary-wide scan confirms `0x680C` (`0x4e2` = 1250) and `0x6810` (`0x3b6` = 950) are the sole occurrences of those constants in the entire executable.

## `smbpbid` Policy Source Chain (`/usr/bin/smbpbid`)

Static analysis of `/usr/bin/smbpbid` (`92,308 B`, ARM A32, SHA-256 `87d096d2729592369cacf63744934c8e3a10bd1e4bacac7344924a50f02a2d10`) shows exactly where `MaxPowerCapValue` comes from at host power-on:

1. **Primary source — live SMBPBI I2C query:**
   - Queries `ReadPowerLimitPolicy` over `/dev/i2c-14` (up to 6 retries).
   - Converts milliwatts to watts (`÷ 1000`) and logs: `"RTX: Power policy from SMBPBI: min={MIN}W max={MAX}W"`.
   - If either value is `0`, rejects the read (`"...returned invalid zeros"`), throws `std::runtime_error`, and falls through to the fallback table.
2. **Fallback — hardcoded PCIe Device-ID table (`0x13E40`, 4 entries × 16-byte stride):**

| PCIe Device ID | SKU Context | Fallback Min | Fallback Max |
|---|---|---|---|
| `0x2BB1` | RTX PRO 6000 Blackwell Workstation (600 W VBIOS) | 150 W | **600 W** |
| `0x2BB4` | RTX PRO 6000 Blackwell Max-Q (300 W VBIOS) | 250 W | **300 W** |
| `0x2C33` | 75 W slot-powered class | 75 W | **75 W** |
| `0x2D30` | 75 W slot-powered class | 75 W | **75 W** |

3. **Unknown PCIe Device IDs:**
   - Defaults to a hardcoded **`600,000 mW` (`600 W`)** for both min and max: `"RTX: Unknown PCIe device ID {DID}, assuming 600W"`.
4. **Boot-time caching:**
   - The resolved `[min, max]` policy is **cached once at host power-on enumeration**. D-Bus getters serve the cached values with no live re-query path.

## Why Host-Side `nvidia-smi -pl 300` Does NOT Recover GB110 Power Budget

Attempting to cap a 600 W Workstation card (`0x2BB1`) down to 300 W from Linux via `nvidia-smi -pl 300` fails for three independent reasons:

1. **VBIOS envelope vs. software cap:** SMBPBI `ReadPowerLimitPolicy` reports the card's VBIOS power-limit envelope (`[150 W, 600 W]`), not a volatile runtime cap.
2. **Enumeration timing:** `nvidia-smi -pl` is volatile and resets on power cycle — *before* `smbpbid` enumerates the card at host power-on and caches `max = 600 W`.
3. **Active 1-second revert:** Even after boot, `vsloshd`'s `enforce()` loop checks the RTX cap every 1 second against its cached target (`600 W`) and **actively reverts any host-side `-pl` change back to 600 W**.

To actually run a 600 W Workstation card at 300 W while giving the GB110 **1,250 W**, the cap has to be changed inside `vsloshd` itself (see [04 — Patch Profiles & Safety](04-patches-and-safety.md)) — or by using the native 300 W Max-Q SKU (`0x2BB4`), which hits the `76–300 W` tier with zero BMC modifications.
