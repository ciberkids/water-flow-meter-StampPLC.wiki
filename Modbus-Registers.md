# Modbus registers

> **Generated** by `tools/wiki/gen-registers.mjs` from `modbus/register_map.h` and
> `net/net_register_map.h`. Do not edit this page — edit the headers, or the descriptions in the
> generator, and re-run it. The two are reconciled: a register declared in a header and described
> nowhere fails the generator, and so does a description for a register that no longer exists.

Every address below is a **holding register** (function codes 3 read, 6 and 16 write).
The device answers for addresses `0` to `751`; anything beyond returns ILLEGAL_DATA_ADDRESS.
Default slave id `1`.

## How to decode a value

| Encoding | Layout |
| --- | --- |
| `uint16` | one register |
| `int16` | one register, two's complement |
| `float32` | 2 registers, IEEE-754, **high word first** |
| `float64` | 4 registers, IEEE-754, **high word first** |
| `uint32` | 2 registers, high word first: `a.b.c.d` as `(a<<24)|(b<<16)|(c<<8)|d` |
| `bytes[6]` | 3 registers, 2 bytes each, high byte first |
| `text` | 2 characters per register, **high byte first**, NUL-padded |

Multi-register values are **high word first**, which is the common Modbus convention but not a
universal one — a client configured for little-endian word order reads a plausible and wrong
number, silently. There is no scaling anywhere: a flow register holds L/min as a real number, not
a fixed-point integer.

## Global registers

| Address | Name | Access | Type | Unit | Meaning |
| --- | --- | --- | --- | --- | --- |
| `0` | `REG_POLLING_RATE_KHZ` | R | `float32` | kHz | Live pulse-sampling rate. Compare against the baseline in the MQTT diagnostics payload; a fall here is an under-sampling regression (§2.1.2). |
| `10` | `REG_CONNECTED_SENSORS_BITMAP` | R | `uint16` | — | Bit *n* set = sensor *n+1* is in use. The persisted companion to each channel's own status flag. |
| `20` | `REG_MASTER_RESET_ALL_SENSORS` | W | `uint16` | — | Write `1` to clear every channel's totals, session and peak. Any other value is ignored. |
| `21` | `REG_MASTER_RESET_ALL_MEASURED` | W | `uint16` | — | Write `1` to clear every channel's measured values but keep its calibration. |
| `22` | `REG_MASTER_RESET_ALL_SESSION` | W | `uint16` | — | Write `1` to clear every channel's session volume only. |
| `23` | `REG_MASTER_RESET_ALL_MAX` | W | `uint16` | — | Write `1` to clear every channel's peak flow and nothing else. The cheapest reset here: the peak is volatile, never written to NVS, so a power cycle already clears it. Its own command because the alternatives destroy something — register 22 takes the session volume with it, register 21 the lifetime total. |
| `30` | `REG_UNDERSAMPLING_FLAGS` | R | `uint16` | — | Bit *n* set = sensor *n+1* is pulsing faster than the sampler can count, so its readings are low. Also published on the MQTT diagnostics topic. |
| `31` | `REG_LED_RED_VOLUME_STEP` | R/W | `uint16` | L | How many litres of cumulative volume make the red LED pulse once. |
| `32` | `REG_LED_RED_PULSE_PERIOD` | R/W | `uint16` | ms | How long that pulse lasts. |
| `34` | `REG_STORAGE_FAULT_CODE` | R | `uint16` | enum | **0 while the device is keeping what it was told to keep.** Any other value means a group of settings or readings has failed to reach flash three consecutive times, and the number says which group — see the storage fault codes table below. Read-only, device-wide, and also published as `storageFault` on the MQTT diagnostics topic. This register exists because every write to non-volatile storage used to discard its result (`DF25`): a device whose store had failed kept publishing correct live flow, session volume and lifetime totals from RAM, and only lost the lifetime totals at the next power cycle, with nothing anywhere reporting it. A master archiving the lifetime figures should alarm on this register — it is the only warning that the device has stopped keeping its own copy. |
| `33` | `REG_DISPLAY_FLOW_UNIT` | R/W | `uint16` | enum | What the PANEL shows flows in: `0` L/min, `1` L/s, `2` m³/h. **A display preference only.** Every wire surface — these registers, MQTT, Home Assistant — stays L/min regardless, so a master must never rescale because somebody changed the screen. |
| `50` | `REG_CLOCK_SET_EPOCH_HI` | R/W | `uint16` | — | Clock: the HIGH word of a Unix epoch to set, staged. Write this and 51, then the magic to 52; nothing happens until then, because two registers are not atomic under FC6 and an epoch composed from one new half and one old one is a timestamp nobody chose. |
| `51` | `REG_CLOCK_SET_EPOCH_LO` | R/W | `uint16` | — | Clock: the LOW word of the staged epoch. See 50. |
| `52` | `REG_CLOCK_APPLY` | W | `uint16` | — | Clock: write `0x5AA5` — the same magic as registers 44 and 730 — to set the clock from the epoch staged in 50-51, with source `operator`. The write is REFUSED as a Modbus exception if the composed value falls outside 2020-01-01 … 2100-01-01, which is `DeviceClock`'s plausibility floor: a drifted RTC comes up in 2000 and a mistyped year is the other case, and both look plausible on a panel. A refusal changes nothing and leaves the staged halves alone, so a retry with a corrected high word need not resend both. Confirm success by reading 53-55 back. |
| `53` | `REG_CLOCK_NOW_HI` | R | `uint16` | s | Clock: HIGH word of the current time, Unix epoch seconds, or 0 when the clock has never been set. Advanced from the MCU between syncs rather than re-read from the RTC, because the RTC shares the I2C bus with the pulse inputs. |
| `54` | `REG_CLOCK_NOW_LO` | R | `uint16` | s | Clock: LOW word of the current time. See 53. |
| `55` | `REG_CLOCK_SOURCE` | R | `uint16` | — | Clock: who says so — 0 none, 1 RTC (it ran across the power cut with VLF clear), 2 operator, 3 NTP. Published beside the time because a master deciding whether to trust a timestamp needs the second question answered too. A 0 here means 53-54 are meaningless rather than 1970. |

## Storage fault codes

`REG_STORAGE_FAULT_CODE` reads `0` on a healthy device. Any other value means one group of settings
or readings has stopped reaching flash. The same number is published as `storageFault` on the MQTT
diagnostics topic. **The panel does not show it yet** — the on-device warning triangle is the second
half of this work and is not built.

How many failures it takes depends on whether anything retries the write, which is a property of the
group and not a global rule:

- the groups written by the once-a-minute pass — the lifetime litres, the calibration, the in-service
  bitmap and the network settings — are re-attempted every minute, and the code appears after **three
  consecutive failures**, so roughly three minutes. One refused write is not reported, because a
  single failure often succeeds on the next attempt once the store compacts.
- everything else is written once, when an operator or a master does something. Nothing comes back to
  retry it, so those codes appear on the **first** failure — waiting for three would mean waiting for
  events that cannot happen. A later successful write of the same group clears the code.

Two things this code cannot tell you, stated so nobody plans around them. It says WHICH GROUP of
keys stopped persisting, never WHY: the underlying error is logged and dropped inside the Arduino
framework, so a full partition and a corrupt page look identical from here. And when more than one
group is failing, the LOWEST code is published — so that a code an operator wrote down still means
the same thing an hour later.

The numbers are append-only. A code is never renumbered or reused, because an integrator's alarm
rule and an operator's note both outlive the firmware that produced them.

| Code | Name | What it means, and what to do |
| --- | --- | --- |
| `0` | `None` | Everything the device was told to keep is reaching flash. This is the value you should see. |
| `1` | `StoreDidNotOpen` | The non-volatile store did not open at boot. Nothing is being saved and nothing was loaded — every setting on the device is at its default, and re-entering them will not make them stick. Power-cycle once; if the code persists the flash partition needs re-initialising, which means a reflash. |
| `2` | `CumulativeLitres` | The **lifetime volumes** have failed to reach flash three passes in a row (the pass runs once a minute). The figures on the panel and the bus are correct and live, but they are held in RAM only: a power cut loses everything accumulated since the last successful save. This is the code to alarm on if anything downstream bills from the totals. |
| `3` | `SensorCalibration` | A channel's calibration is not reaching flash. The channel measures correctly now and will come back as `SET?` after a power cycle, having lost its q_max, multiplier, offset and pulses-per-litre. |
| `4` | `Topology` | The sensor cascade topology (which channel feeds which) is not reaching flash. A change just made to it will not survive a power cycle: the device will come back on the previous topology, and a cascade's delivered total will be wrong until it is re-entered. |
| `5` | `ConnectedBitmap` | Which channels are in service is not reaching flash. After a power cycle the device may come back with the wrong set of channels enabled — a channel that reads `--` rather than a figure. |
| `6` | `LinkSettings` | The RS485 slave id, baud rate, parity or stop bits are not reaching flash. **Read this one carefully:** if a link change was applied and then rolled back, the rollback also failed to persist, so the device will come back at the next boot on the settings that broke the link. |
| `7` | `FlowUnit` | The panel's flow unit is not reaching flash. A display preference only — no wire surface changes. |
| `8` | `LedSettings` | The red LED's volume step or pulse period is not reaching flash. Cosmetic; the LED works, it will return to defaults after a power cycle. |
| `9` | `NetworkSettings` | The WiFi and MQTT settings are not reaching flash. A partial failure here is the awkward one: absent keys keep their old values on load, so the device can come back with a MIXTURE of old and new credentials. Re-apply and watch for this code clearing before trusting what is stored. |
| `10` | `CommandEpoch` | The MQTT reset-command rate limit is not reaching flash. The guard still works while the device is up; a reboot re-arms it, so a repeated remote reset command could be accepted sooner than the limit intends. |
| `11` | `PackAttemptCounter` | The menu-pack load-attempt counter is not reaching flash. A pack that crashes the display could be retried indefinitely instead of being given up on. |
| `12` | `FactoryResetErase` | A factory reset could not erase the store. **The reset did not happen** — the device rebooted looking reset while the old settings are still in flash. Do not assume the device is clean. |
| `13` | `TopologyNotAForest` | **The stored topology read back intact and does not make sense** — it contains a loop, a channel naming itself, or a parent this device does not have. Nothing is wrong with the flash, so this is not a reason to suspect the hardware. Every channel has reverted to being its own root, which is the parallel installation and the one arrangement that cannot over-count water; a cascade's delivered total will be wrong until the topology is re-entered. The serial console names the offending channel at boot. |

Codes `1`-`31` belong to storage; `32` upward is reserved, so the next subsystem to earn a place
beside the warning triangle cannot renumber these.

## Serial link

Changing the port the master is talking over cannot take effect field by field — a slave id that
applied before the baud rate would strand the master mid-conversation. So these four are **staged**
and applied together.

| Address | Name | Access | Type | Unit | Meaning |
| --- | --- | --- | --- | --- | --- |
| `40` | `REG_LINK_SLAVE_ID` | R/W | `uint16` | — | Staged. 1..247. |
| `41` | `REG_LINK_BAUD_INDEX` | R/W | `uint16` | index | Staged. An index into the supported baud list, not the baud rate itself. |
| `42` | `REG_LINK_PARITY` | R/W | `uint16` | enum | Staged. `0` none, `1` odd, `2` even. |
| `43` | `REG_LINK_STOP_BITS` | R/W | `uint16` | — | Staged. 1 or 2. |
| `44` | `REG_LINK_APPLY` | W | `uint16` | magic | Write `0x5AA5` to commit the four staged values and re-bind the port. See *The apply protocol* below. |
| `45` | `REG_LINK_REVISION` | R | `uint16` | — | Increments on every successful apply, so a master can confirm its write took effect. |

## Per-sensor blocks

8 channels, 40 registers each, starting at `100`. Sensor *n* (1-based) begins at `100 + (n-1) x 40`:

| S1 | S2 | S3 | S4 | S5 | S6 | S7 | S8 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `100` | `140` | `180` | `220` | `260` | `300` | `340` | `380` |

Offsets within a block:

| Offset | Name | Access | Type | Unit | Meaning |
| --- | --- | --- | --- | --- | --- |
| `+0` | `OFF_STATUS_FLAGS` | R | `uint16` | — | Bit 0 = in use, bit 1 = calibration valid. A channel that is not in use publishes zeros for every measured field rather than being absent. |
| `+1` | `OFF_INSTANT_FLOW` | R | `float32` | L/min | Instantaneous flow. |
| `+3` | `OFF_CUMULATIVE_LITERS` | R | `float64` | L | Lifetime volume. `float64` because litre resolution over years of accumulation exceeds `float32`. |
| `+7` | `OFF_CUMULATIVE_M3` | R | `float64` | m³ | The same lifetime volume in cubic metres — the figure the panel shows. |
| `+11` | `OFF_SESSION_LITERS` | R | `float32` | L | Volume since the last session reset. |
| `+13` | `OFF_SESSION_M3` | R | `float32` | m³ | The same session volume in cubic metres. `float32`, unlike the lifetime pair: a session is short enough that it cannot outrun the precision. |
| `+15` | `OFF_MAX_FLOW` | R | `float32` | L/min | Peak flow since the last reset. Volatile — it is not persisted across a reboot. |
| `+17` | `OFF_CMD_RESET_SESSION` | W | `uint16` | — | Write `1` to clear this channel's session volume. |
| `+18` | `OFF_CMD_RESET_ALL` | W | `uint16` | — | Write `1` to clear this channel's totals, session and peak. |
| `+19` | `OFF_CMD_RESET_CONFIG` | W | `uint16` | — | Write `1` to decommission this channel: the calibration returns to defaults **and every measurement is destroyed** — cumulative volume, session volume, peak and pulse count — with the zeroed lifetime total persisted to NVS. The name undersells it; use `OFF_CMD_RESET_CALIBRATION` if the totals must survive. It also clears the channel's Nyquist override, so this channel's bit in `REG_UNDERSAMPLING_FLAGS` does not stay lit on a channel that no longer has a configuration to undersample. |
| `+20` | `OFF_CFG_Q_MAX` | R/W | `uint16` | L/min | Rated maximum flow, from the meter's datasheet. |
| `+21` | `OFF_CFG_F_MULT` | R/W | `int16` | — | Formula calibration: the multiplier in `F = mult*Q + adjust`. Used as a DIVISOR when converting pulses to flow, so the legal range is 1..32767 and `configIsValid` now ENFORCES it: `0` and every negative value are refused on this register. A negative multiplier used to be accepted and made the channel read `0.00` at every frequency while reporting itself ready. |
| `+22` | `OFF_CFG_ADJUST` | R/W | `int16` | — | Formula calibration: the additive term in `F = mult*Q + adjust`. The legal range is `0 .. q_max * mult` and `configIsValid` ENFORCES both ends: a NEGATIVE offset is refused outright on every route, with no §5.5 override, because the engine computes `(F - adjust) / mult` and a negative offset therefore reads POSITIVE flow at zero pulses — a dry pipe reporting flow and accumulating volume. Enter a datasheet whose linear fit has a negative intercept as pulses-per-litre, or with the intercept at 0. The upper bound is the frequency the channel reaches at `q_max`; it was ten times looser until DF14, which is what allowed the case above. |
| `+23` | `OFF_CFG_CAL_TYPE` | R/W | `uint16` | enum | How this channel is calibrated: `0` formula (uses the two fields above), `1` pulses per litre (uses the field below). |
| `+24` | `OFF_CFG_PULSES_PER_L` | R/W | `uint16` | pulses/L | Pulses-per-litre calibration, exact. The formula fields cannot express it: `f_multiplier` is an integer used as a divisor, so a 450 pulses/L meter would need 7.5 and the nearest integers carry a 6 % error on every reading. |
| `+25` | `OFF_CMD_RESET_CALIBRATION` | W | `uint16` | — | Write `1` to return this channel's calibration to defaults and **nothing else** — cumulative volume, session volume and peak are all kept and keep accumulating. For the meter swap: a broken sensor replaced by one with different characteristics, where the volume already measured is real. Clears the channel's Nyquist override with it — the override described the configuration that just went, so no bit in `REG_UNDERSAMPLING_FLAGS` outlives the meter that earned it. (The replacement's first figures are sampling-checked regardless: the check is deferred to the write that completes the configuration, never skipped.) The channel reads `SET?` until new figures are entered, because a defaulted config has `q_max = 0` and so fails `configIsValid`. |

Offsets `+26` to `+39` are unassigned and read as zero — headroom, so a new per-channel field never has to move an address an integrator has already deployed against.

### Reading sensor 3's flow, as an example

```
sensor 3 base   = 100 + (3-1) x 40 = 180
flow offset     = +1  (float32, 2 registers)
read holding    = 181, count 2
decode          = high word first -> IEEE-754 float32 -> L/min
```

Check bit 0 of that block's status flags first. A channel that is not in use reads zero for every
measured field, and zero flow is also a legitimate reading from a working meter.

## Network block

Addresses `500` to `751`, placed above the sensor blocks so the channel count can grow into `420`..`499` without moving anything.

| Address | Name | Access | Type | Regs | Meaning |
| --- | --- | --- | --- | --- | --- |
| `500` | `kWifiEnabled` | R/W | `uint16` | 1 | Staged. `0`/`1`. With WiFi disabled and no credentials the radio is never powered at all. |
| `501` | `kWifiState` | R | `uint16` | 1 | `0` disabled, `1` idle, `2` connecting, `3` connected, `4` retrying, `5` AP portal, `6` failed. |
| `502` | `kWifiRssi` | R | `int16` | 1 | dBm, negative. Only meaningful while connected. |
| `503` | `kWifiIp` | R | `uint32` | 2 | Station address, `0` before DHCP completes. |
| `505` | `kWifiMac` | R | `bytes[6]` | 3 | Station MAC. Its last three bytes are the `<mac-suffix>` every MQTT identity is derived from. |
| `510` | `kWifiSsid` | R/W | `text` | 16 | Staged. 32 bytes. |
| `526` | `kWifiPsk` | W | `text` | 32 | Staged. 64 bytes. **Reads back as zeros** — an operator secret the device never hands out. |
| `560` | `kMqttEnabled` | R/W | `uint16` | 1 | Staged. `0`/`1`. |
| `561` | `kMqttState` | R | `uint16` | 1 | `0` off (client disabled), `1` unset (enabled, no broker configured), `2` down (configured, not connected), `3` connected. The same four states the panel's MQTT row shows, from one function — `plc::mqttLinkState`. |
| `562` | `kMqttPort` | R/W | `uint16` | 1 | Staged. Default `1883`. |
| `563` | `kMqttPeriodS` | R/W | `uint16` | 1 | Staged. Publish period in seconds, clamped to 1..3600, default 10. Note the 60 s heartbeat below becomes the effective cadence above 60. |
| `564` | `kMqttFlags` | R/W | `uint16` | 1 | Staged. Bit 0 Home Assistant discovery, bit 1 QoS 1 for telemetry. **Bit 2 is reserved** (it briefly carried a TLS toggle; TLS is out of scope and the bit was left unused rather than reassigned). Writing this register sets every flag, so a read-modify-write is mandatory. |
| `565` | `kMqttLastCmdResult` | R | `uint16` | 1 | `0` idle (none since boot), `1` accepted, `2` rate-limited, `3` retained-ignored, `4` bad-payload, `5` unknown-command. Sticky — it describes the last command, not the last poll (R4.4.2d). Also published as `lastCmd` in the diagnostics payload and shown on the M.I3 panel page. |
| `570` | `kMqttHost` | R/W | `text` | 32 | Staged. 64 bytes. |
| `602` | `kMqttUser` | R/W | `text` | 16 | Staged. 32 bytes. |
| `618` | `kMqttPassword` | W | `text` | 16 | Staged. 32 bytes. **Reads back as zeros.** |
| `634` | `kMqttBaseTopic` | R/W | `text` | 24 | Staged. 48 bytes. Defaults to `watermeter/<mac-suffix>`. Refused — not repaired — if it contains `+`, `#`, an interior `//`, or a leading or trailing `/`. |
| `658` | `kMqttPrefix` | R/W | `text` | 16 | Staged. 32 bytes. The Home Assistant discovery prefix, default `homeassistant`. |
| `675` | `kPortalRemainingS` | R | `uint16` | 1 | Seconds left before the provisioning AP shuts itself down. `0` when no portal is open. |
| `676` | `kApSsid` | R | `text` | 16 | The SSID the device broadcasts while provisioning: `water_flow_meter_<n>`, stable for the life of the board. |
| `692` | `kApPassword` | R | `text` | 16 | The AP passphrase, **readable in clear** — deliberately, unlike every other secret here. It describes an access point the device is broadcasting, which anyone in radio range can already see, and a remote operator needs it to direct somebody standing at the panel. |
| `708` | `kApIp` | R | `uint32` | 2 | The device's address on its own AP. |
| `710` | `kPortalReset` | W | `uint16` | 1 | Write `0x5AA5` to restore the portal login to `admin`/`admin`. Acts IMMEDIATELY rather than staging — a recovery action that needs a second write is one somebody gets half-way through. |
| `712` | `kPortalUser` | R/W | `text` | 8 | Staged. 16 bytes. |
| `720` | `kPortalPasswordReserved` | R | `uint16` | 10 | **Reserved, 720-729.** `kPortalPassword` used to start here and claim 16 registers for its 32 bytes, which it did not have: `kApply` sits at 730, so only bytes 0..19 were writable and a master aiming at byte 20 committed the block instead. The field moved to 736 rather than the apply protocol moving, because 730-732 are the addresses §5 tabulates. Writes here are ignored, as §5.1 says a non-writable address in the block is. |
| `730` | `kApply` | W | `uint16` | 1 | Write `0x5AA5` to commit every staged field in this block. A block write spanning this register commits LAST, after the rest of the frame has staged, and a non-magic value passed over by such a write is ignored rather than excepting (§5.1) — unlike a single-register write here, which reports the refusal. |
| `731` | `kRevision` | R | `uint16` | 1 | Increments on every successful apply. |
| `732` | `kLastError` | R | `uint16` | 1 | Why the last apply failed: `0` none, `1` nothing staged, `2` bad magic, `3` invalid value. |
| `736` | `kPortalPassword` | W | `text` | 16 | Staged. 32 bytes, all of them writable — see `kPortalPasswordReserved` for why this is not at 720. **Reads back as zeros.** |

Writing a read-only address in this block is **not an error** — it is ignored — so a block write
spanning the whole region succeeds rather than excepting part-way through.

## The apply protocol

One mechanism, two instances: the serial link block and the network block both stage writes and
commit on a magic value of `0x5AA5`.

```
1. write the value registers      -> STAGED, not in force, and they read back as staged
2. write 0x5AA5 to the apply reg  -> validated, then committed together
3. read the revision register     -> incremented, so the write is confirmed
   (or read the error register)   -> why it was refused, if it was
```

Staging is what makes a remote reconfiguration safe over the very link being reconfigured, and the
revision register is what makes success observable rather than assumed. Two exceptions, both
deliberate: the sensor commands and the portal-login reset act immediately, because a reset that
needs a second write is one an operator gets half-way through.

