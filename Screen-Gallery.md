# Screen Gallery

Every screen of the **default menu**, as the web designer draws it. The values are the designer's
sample values, not readings from a device.

> **Generated.** `web/mockup/tools/screenshots/capture.mjs` captures the pictures into
> `graphics/screens/`, and `tools/wiki/gen-gallery.mjs` lays them out in the same levels and order
> as [[Screen Navigation]]. After changing the menu, run `npm run capture:screens` in `web/mockup`
> and commit the pictures.

Screens are numbered by their position in their level: **DOWN** goes to the next number and **UP**
to the previous one. A setting with a value editor shows its editor next to it; ENTER opens it.

## Root ring (info pages)

| # | Screen |
| --- | --- |
| **#1** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/info-p0-global-status.png" width="320" alt="P0 - Global Status"><br>**P0 - Global Status** · `info-p0-global-status` |
| **#2** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/info-p1-instant-flow.png" width="320" alt="P1 - Instant Flow"><br>**P1 - Instant Flow** · `info-p1-instant-flow` |
| **#3** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/info-p2-cumulative-m3.png" width="320" alt="P2 - Cumulative Volume"><br>**P2 - Cumulative Volume** · `info-p2-cumulative-m3` |
| **#4** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/info-p3-session-m3.png" width="320" alt="P3 - Session Volume"><br>**P3 - Session Volume** · `info-p3-session-m3` |
| **#5** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/info-p4-max-flow.png" width="320" alt="P4 - Max Flow Since Reset"><br>**P4 - Max Flow Since Reset** · `info-p4-max-flow` |
| **#6** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/info-p5-enter-config.png" width="320" alt="P5 - Enter Configuration"><br>**P5 - Enter Configuration** · `info-p5-enter-config` |
| **#7** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/info-p6-factory-reset.png" width="320" alt="P6 - Factory Reset"><br>**P6 - Factory Reset** · `info-p6-factory-reset` |
| **#8** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/net-wifi-root.png" width="320" alt="WIFI - WiFi"><br>**WIFI - WiFi** · `net-wifi-root` |
| **#9** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/net-mqtt-root.png" width="320" alt="MQTT - MQTT"><br>**MQTT - MQTT** · `net-mqtt-root` |

**#10 · SELECT MENU** is appended to this level by the firmware and opens the Select
Menu (pack selector). Both are drawn by the firmware, not from the dataset, so the designer cannot
show them and they have no picture here.

## Level: P5 - Enter Configuration

| # | Screen |
| --- | --- |
| **#1** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-modbus.png" width="320" alt="CFG.M - Modbus"><br>**CFG.M - Modbus** · `config-modbus` |
| **#2** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-display.png" width="320" alt="CFG.D - Display"><br>**CFG.D - Display** · `config-display` |
| **#3** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-sensors.png" width="320" alt="CFG.S - Sensors"><br>**CFG.S - Sensors** · `config-sensors` |
| **#4** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-root-back.png" width="320" alt="C.BACK - Back"><br>**C.BACK - Back** · `config-root-back` |

## Level: CFG.M - Modbus

| # | Screen | Its editor |
| --- | --- | --- |
| **#1** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-modbus-slave-id.png" width="320" alt="M1 - Modbus ID"><br>**M1 - Modbus ID** · `config-modbus-slave-id` | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-modbus-slave-id-edit.png" width="320" alt="M1.V - Edit Modbus ID"><br>`config-modbus-slave-id-edit` |
| **#2** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-modbus-baud-rate.png" width="320" alt="M2 - Baud Rate"><br>**M2 - Baud Rate** · `config-modbus-baud-rate` | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-modbus-baud-rate-edit.png" width="320" alt="M2.V - Edit Baud Rate"><br>`config-modbus-baud-rate-edit` |
| **#3** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-modbus-parity.png" width="320" alt="M3 - Parity"><br>**M3 - Parity** · `config-modbus-parity` | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-modbus-parity-edit.png" width="320" alt="M3.V - Edit Parity"><br>`config-modbus-parity-edit` |
| **#4** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-modbus-stop-bits.png" width="320" alt="M4 - Stop Bits"><br>**M4 - Stop Bits** · `config-modbus-stop-bits` | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-modbus-stop-bits-edit.png" width="320" alt="M4.V - Edit Stop Bits"><br>`config-modbus-stop-bits-edit` |
| **#5** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-modbus-back.png" width="320" alt="M.BACK - Back"><br>**M.BACK - Back** · `config-modbus-back` |  |

## Level: CFG.D - Display

| # | Screen | Its editor |
| --- | --- | --- |
| **#1** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-display-led-volume.png" width="320" alt="D1 - LED Pulse Volume"><br>**D1 - LED Pulse Volume** · `config-display-led-volume` | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-display-led-volume-edit.png" width="320" alt="D1.V - Edit LED Pulse Volume"><br>`config-display-led-volume-edit` |
| **#2** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-display-led-period.png" width="320" alt="D2 - LED Pulse Period"><br>**D2 - LED Pulse Period** · `config-display-led-period` | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-display-led-period-edit.png" width="320" alt="D2.V - Edit LED Pulse Period"><br>`config-display-led-period-edit` |
| **#3** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-display-flow-unit.png" width="320" alt="D3 - Flow unit"><br>**D3 - Flow unit** · `config-display-flow-unit` | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-display-flow-unit-edit.png" width="320" alt="D3.V - Edit Flow unit"><br>`config-display-flow-unit-edit` |
| **#4** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-display-back.png" width="320" alt="D.BACK - Back"><br>**D.BACK - Back** · `config-display-back` |  |

## Level: CFG.S - Sensors

| # | Screen |
| --- | --- |
| **#1** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-sensor-1.png" width="320" alt="SEN1 - Sensor 1"><br>**SEN1 - Sensor 1** · `config-sensor-1` |
| **#2** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-sensor-2.png" width="320" alt="SEN2 - Sensor 2"><br>**SEN2 - Sensor 2** · `config-sensor-2` |
| **#3** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-sensor-3.png" width="320" alt="SEN3 - Sensor 3"><br>**SEN3 - Sensor 3** · `config-sensor-3` |
| **#4** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-sensor-4.png" width="320" alt="SEN4 - Sensor 4"><br>**SEN4 - Sensor 4** · `config-sensor-4` |
| **#5** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-sensor-5.png" width="320" alt="SEN5 - Sensor 5"><br>**SEN5 - Sensor 5** · `config-sensor-5` |
| **#6** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-sensor-6.png" width="320" alt="SEN6 - Sensor 6"><br>**SEN6 - Sensor 6** · `config-sensor-6` |
| **#7** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-sensor-7.png" width="320" alt="SEN7 - Sensor 7"><br>**SEN7 - Sensor 7** · `config-sensor-7` |
| **#8** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-sensor-8.png" width="320" alt="SEN8 - Sensor 8"><br>**SEN8 - Sensor 8** · `config-sensor-8` |
| **#9** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-sensor-back.png" width="320" alt="SEN.BACK - Back"><br>**SEN.BACK - Back** · `config-sensor-back` |

## Level: shared by SEN1 - Sensor 1 .. SEN8 - Sensor 8 (8 entries, content follows the selected sensor)

| # | Screen | Its editor |
| --- | --- | --- |
| **#1** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-s1-connected.png" width="320" alt="S1 - Connected"><br>**S1 - Connected** · `config-s1-connected` | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-s1-connected-edit.png" width="320" alt="S1.V - Edit Connected"><br>`config-s1-connected-edit` |
| **#2** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-s2-calibration.png" width="320" alt="S2 - Calibration"><br>**S2 - Calibration** · `config-s2-calibration` | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-s2-calibration-edit.png" width="320" alt="S2.V - Edit Calibration"><br>`config-s2-calibration-edit` |
| **#3** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-s3-pulses-per-l.png" width="320" alt="S3 - Pulses per litre"><br>**S3 - Pulses per litre** · `config-s3-pulses-per-l` | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-s3-pulses-per-l-edit.png" width="320" alt="S3.V - Edit Pulses per litre"><br>`config-s3-pulses-per-l-edit` |
| **#4** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-s4-multiplier.png" width="320" alt="S4 - Multiplier (F)"><br>**S4 - Multiplier (F)** · `config-s4-multiplier` | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-s4-multiplier-edit.png" width="320" alt="S4.V - Edit Multiplier (F)"><br>`config-s4-multiplier-edit` |
| **#5** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-s5-adjust.png" width="320" alt="S5 - Adjust"><br>**S5 - Adjust** · `config-s5-adjust` | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-s5-adjust-edit.png" width="320" alt="S5.V - Edit Adjust"><br>`config-s5-adjust-edit` |
| **#6** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-s6-max-flow.png" width="320" alt="S6 - Max Flow (Q)"><br>**S6 - Max Flow (Q)** · `config-s6-max-flow` | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-s6-max-flow-edit.png" width="320" alt="S6.V - Edit Max Flow (Q)"><br>`config-s6-max-flow-edit` |
| **#7** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-sensor-settings-reset-cal.png" width="320" alt="S.RESET - Reset calibration"><br>**S.RESET - Reset calibration** · `config-sensor-settings-reset-cal` |  |
| **#8** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/config-sensor-settings-back.png" width="320" alt="S.BACK - Back"><br>**S.BACK - Back** · `config-sensor-settings-back` |  |

## Level: WIFI - WiFi

| # | Screen |
| --- | --- |
| **#1** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/net-wifi-info.png" width="320" alt="W.I1 - WiFi"><br>**W.I1 - WiFi** · `net-wifi-info` |
| **#2** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/net-wifi-info-2.png" width="320" alt="W.I2 - WiFi link"><br>**W.I2 - WiFi link** · `net-wifi-info-2` |
| **#3** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/net-wifi-portal-reset.png" width="320" alt="W4 - Reset portal login"><br>**W4 - Reset portal login** · `net-wifi-portal-reset` |
| **#4** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/net-wifi-ap-info.png" width="320" alt="W6 - AP info"><br>**W6 - AP info** · `net-wifi-ap-info` |
| **#5** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/net-wifi-back.png" width="320" alt="W.BACK - Back"><br>**W.BACK - Back** · `net-wifi-back` |

## Level: MQTT - MQTT

| # | Screen |
| --- | --- |
| **#1** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/net-mqtt-info.png" width="320" alt="M.I1 - MQTT"><br>**M.I1 - MQTT** · `net-mqtt-info` |
| **#2** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/net-mqtt-info-2.png" width="320" alt="M.I2 - MQTT broker"><br>**M.I2 - MQTT broker** · `net-mqtt-info-2` |
| **#3** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/net-mqtt-info-3.png" width="320" alt="M.I3 - MQTT publish"><br>**M.I3 - MQTT publish** · `net-mqtt-info-3` |
| **#4** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/net-mqtt-back.png" width="320" alt="M.BACK - Back"><br>**M.BACK - Back** · `net-mqtt-back` |

## Level: P2 - Cumulative Volume

| # | Screen |
| --- | --- |
| **#1** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/confirm-reset-totals.png" width="320" alt="Reset totals?"><br>**Reset totals?** · `confirm-reset-totals` |
| **#2** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/confirm-reset-totals-back.png" width="320" alt="Reset totals - Back"><br>**Reset totals - Back** · `confirm-reset-totals-back` |

## Level: P3 - Session Volume

| # | Screen |
| --- | --- |
| **#1** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/confirm-reset-session.png" width="320" alt="Reset session?"><br>**Reset session?** · `confirm-reset-session` |
| **#2** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/confirm-reset-session-back.png" width="320" alt="Reset session - Back"><br>**Reset session - Back** · `confirm-reset-session-back` |

## Level: P4 - Max Flow Since Reset

| # | Screen |
| --- | --- |
| **#1** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/confirm-reset-max-flow.png" width="320" alt="Reset peak flow?"><br>**Reset peak flow?** · `confirm-reset-max-flow` |
| **#2** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/confirm-reset-max-flow-back.png" width="320" alt="Reset peak flow - Back"><br>**Reset peak flow - Back** · `confirm-reset-max-flow-back` |

## Level: S.RESET - Reset calibration

| # | Screen |
| --- | --- |
| **#1** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/confirm-reset-calibration.png" width="320" alt="Reset calibration?"><br>**Reset calibration?** · `confirm-reset-calibration` |
| **#2** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/confirm-reset-calibration-back.png" width="320" alt="Reset calibration - Back"><br>**Reset calibration - Back** · `confirm-reset-calibration-back` |

## Level: P6 - Factory Reset

| # | Screen |
| --- | --- |
| **#1** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/confirm-factory-reset.png" width="320" alt="Factory reset?"><br>**Factory reset?** · `confirm-factory-reset` |
| **#2** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/confirm-factory-reset-back.png" width="320" alt="Factory reset - Back"><br>**Factory reset - Back** · `confirm-factory-reset-back` |

## Level: W4 - Reset portal login

| # | Screen |
| --- | --- |
| **#1** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/confirm-reset-portal-login.png" width="320" alt="Reset portal login?"><br>**Reset portal login?** · `confirm-reset-portal-login` |
| **#2** | <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/confirm-reset-portal-login-back.png" width="320" alt="Reset portal login - Back"><br>**Reset portal login - Back** · `confirm-reset-portal-login-back` |

## Outside the levels

Screens no UP/DOWN ring holds: the message shown after a confirmed reset, and the idle state.

| Screen | |
| --- | --- |
| <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/state-idle.png" width="320" alt="Idle (display off)"> | **Idle (display off)** · `state-idle` |
| <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/toast-totals-reset.png" width="320" alt="Totals reset"> | **Totals reset** · `toast-totals-reset` |
| <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/toast-session-reset.png" width="320" alt="Session reset"> | **Session reset** · `toast-session-reset` |
| <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/toast-max-flow-reset.png" width="320" alt="Peak flow reset"> | **Peak flow reset** · `toast-max-flow-reset` |
| <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/toast-portal-login-reset.png" width="320" alt="Portal login reset"> | **Portal login reset** · `toast-portal-login-reset` |
| <img src="https://raw.githubusercontent.com/ciberkids/water-flow-meter-StampPLC/main/graphics/screens/toast-calibration-reset.png" width="320" alt="Calibration reset"> | **Calibration reset** · `toast-calibration-reset` |
