# Screen Navigation

Every screen on the panel and how you get from one to another. It shows **screens only**: what each one
displays and the value editors behind setting pages are left out, so the shape of the menu stays visible.

> This diagram is **generated** from `web/mockup/src/data/screens.json` by `tools/wiki/gen-diagrams.mjs`,
> and published from `docs/diagrams/ui_navigation_tree.mermaid`. It changes when the dataset changes; to
> change the menu, edit the dataset (see [[UI Dataset Contract]]), never this page.

## How to read it

- **A box with a title is a level.** The screens inside it form a ring: **DOWN** steps to the next
  number (`#1`, `#2`, ...), **UP** to the previous one, and both wrap at the ends. Follow the numbers, not
  the position on the page: the layout places boxes to keep arrows short, not in ring order. Those steps
  are not drawn, because they hold everywhere.
- **An arrow is ENTER**, going down into the level it points at.
- **Every level ends with a `Back` screen.** ENTER on it goes up one level. There is no back button.
- **ENTER held for 1.5 s** returns to P0 - Global Status from anywhere in the menu.
- **UP + DOWN together** turns the display off and returns to P0.
- **Screens marked *only when*** appear only for that setting. S3 shows for a pulses-per-litre sensor, S4
  and S5 for a multiplier one.
- **The eight sensors share one settings level.** SEN1 to SEN8 all open the same S1 to S.BACK screens,
  showing the values of the sensor you picked.
- **`Reset ...?` and `Factory reset?` are confirm screens**, and they work the other way round so a slip
  cannot erase data: a short ENTER **leaves** without acting, and only holding ENTER confirms. The hold
  is 1.5 s for the session and the peak flow, 3 s for totals, calibration and the portal login, and
  30 s for a factory reset.
- **The Select Menu** is drawn by the firmware and is in no screen table. It opens from the `SELECT MENU`
  page at the end of the root ring, or by holding **UP + DOWN + ENTER for 3 s** from any screen.

The full gesture rules are in `docs/Requirements/Gesture_Reference.md`. To see what each screen looks
like, open the [[Screen Gallery]].

## The tree

```mermaid
flowchart LR
    subgraph L0["Root ring (info pages)"]
        info_p0_global_status["#1 · P0 - Global Status"]
        info_p1_instant_flow["#2 · P1 - Instant Flow"]
        info_p2_cumulative_m3["#3 · P2 - Cumulative Volume"]
        info_p3_session_m3["#4 · P3 - Session Volume"]
        info_p4_max_flow["#5 · P4 - Max Flow Since Reset"]
        info_p5_enter_config["#6 · P5 - Enter Configuration"]
        info_p6_factory_reset["#7 · P6 - Factory Reset"]
        net_wifi_root["#8 · WIFI - WiFi"]
        net_mqtt_root["#9 · MQTT - MQTT"]
        ui_select_menu["#10 · SELECT MENU - appended by the firmware<br/><i>ENTER opens the pack selector</i>"]
    end
    subgraph L1["Level: P5 - Enter Configuration"]
        config_modbus["#1 · CFG.M - Modbus"]
        config_display["#2 · CFG.D - Display"]
        config_sensors["#3 · CFG.S - Sensors"]
        config_root_back["#4 · C.BACK - Back"]
    end
    subgraph L2["Level: CFG.M - Modbus"]
        config_modbus_slave_id["#1 · M1 - Modbus ID"]
        config_modbus_baud_rate["#2 · M2 - Baud Rate"]
        config_modbus_parity["#3 · M3 - Parity"]
        config_modbus_stop_bits["#4 · M4 - Stop Bits"]
        config_modbus_back["#5 · M.BACK - Back"]
    end
    subgraph L3["Level: CFG.D - Display"]
        config_display_led_volume["#1 · D1 - LED Pulse Volume"]
        config_display_led_period["#2 · D2 - LED Pulse Period"]
        config_display_flow_unit["#3 · D3 - Flow unit"]
        config_display_back["#4 · D.BACK - Back"]
    end
    subgraph L4["Level: CFG.S - Sensors"]
        config_sensor_1["#1 · SEN1 - Sensor 1"]
        config_sensor_2["#2 · SEN2 - Sensor 2"]
        config_sensor_3["#3 · SEN3 - Sensor 3"]
        config_sensor_4["#4 · SEN4 - Sensor 4"]
        config_sensor_5["#5 · SEN5 - Sensor 5"]
        config_sensor_6["#6 · SEN6 - Sensor 6"]
        config_sensor_7["#7 · SEN7 - Sensor 7"]
        config_sensor_8["#8 · SEN8 - Sensor 8"]
        config_sensor_back["#9 · SEN.BACK - Back"]
    end
    subgraph L5["Level: shared by SEN1 - Sensor 1 .. SEN8 - Sensor 8 (8 entries, content follows the selected sensor)"]
        config_s1_connected["#1 · S1 - Connected"]
        config_s2_calibration["#2 · S2 - Calibration"]
        config_s3_pulses_per_l["#3 · S3 - Pulses per litre<br/><i>only when config.sensor.calibrationType = 1</i>"]
        config_s4_multiplier["#4 · S4 - Multiplier (F)<br/><i>only when config.sensor.calibrationType = 0</i>"]
        config_s5_adjust["#5 · S5 - Adjust<br/><i>only when config.sensor.calibrationType = 0</i>"]
        config_s6_max_flow["#6 · S6 - Max Flow (Q)"]
        config_sensor_settings_reset_cal["#7 · S.RESET - Reset calibration"]
        config_sensor_settings_back["#8 · S.BACK - Back"]
    end
    subgraph L6["Level: WIFI - WiFi"]
        net_wifi_info["#1 · W.I1 - WiFi"]
        net_wifi_info_2["#2 · W.I2 - WiFi link"]
        net_wifi_portal_reset["#3 · W4 - Reset portal login"]
        net_wifi_ap_info["#4 · W6 - AP info"]
        net_wifi_back["#5 · W.BACK - Back"]
    end
    subgraph L7["Level: MQTT - MQTT"]
        net_mqtt_info["#1 · M.I1 - MQTT"]
        net_mqtt_info_2["#2 · M.I2 - MQTT broker"]
        net_mqtt_info_3["#3 · M.I3 - MQTT publish"]
        net_mqtt_back["#4 · M.BACK - Back"]
    end
    subgraph L8["Level: P2 - Cumulative Volume"]
        confirm_reset_totals["#1 · Reset totals?"]
        confirm_reset_totals_back["#2 · Reset totals - Back"]
    end
    subgraph L9["Level: P3 - Session Volume"]
        confirm_reset_session["#1 · Reset session?"]
        confirm_reset_session_back["#2 · Reset session - Back"]
    end
    subgraph L10["Level: P4 - Max Flow Since Reset"]
        confirm_reset_max_flow["#1 · Reset peak flow?"]
        confirm_reset_max_flow_back["#2 · Reset peak flow - Back"]
    end
    subgraph L11["Level: S.RESET - Reset calibration"]
        confirm_reset_calibration["#1 · Reset calibration?"]
        confirm_reset_calibration_back["#2 · Reset calibration - Back"]
    end
    subgraph L12["Level: P6 - Factory Reset"]
        confirm_factory_reset["#1 · Factory reset?"]
        confirm_factory_reset_back["#2 · Factory reset - Back"]
    end
    subgraph L13["Level: W4 - Reset portal login"]
        confirm_reset_portal_login["#1 · Reset portal login?"]
        confirm_reset_portal_login_back["#2 · Reset portal login - Back"]
    end
    subgraph FW["Firmware-drawn, in no screen table"]
        pack_selector["Select Menu (pack selector)<br/><i>UP+DOWN+ENTER held 3 s, from any screen at any depth</i><br/><i>UP/DOWN move - ENTER selects and reboots - held ENTER leaves</i>"]
        pack_note["Two routes in.<br/><i>Loadable_UI_Menu_Packs 3.4s root-level entry is built - see SELECT MENU in the root ring -<br/>and the three-button gesture still works when a pack draws nothing.</i>"]
    end
    info_p2_cumulative_m3 -- ENTER --> confirm_reset_totals
    info_p3_session_m3 -- ENTER --> confirm_reset_session
    info_p4_max_flow -- ENTER --> confirm_reset_max_flow
    info_p5_enter_config -- ENTER --> config_modbus
    config_modbus -- ENTER --> config_modbus_slave_id
    config_display -- ENTER --> config_display_led_volume
    config_sensors -- ENTER --> config_sensor_1
    config_sensor_1 -- ENTER --> config_s1_connected
    config_sensor_2 -- ENTER --> config_s1_connected
    config_sensor_3 -- ENTER --> config_s1_connected
    config_sensor_4 -- ENTER --> config_s1_connected
    config_sensor_5 -- ENTER --> config_s1_connected
    config_sensor_6 -- ENTER --> config_s1_connected
    config_sensor_7 -- ENTER --> config_s1_connected
    config_sensor_8 -- ENTER --> config_s1_connected
    config_sensor_settings_reset_cal -- ENTER --> confirm_reset_calibration
    net_wifi_root -- ENTER --> net_wifi_info
    net_mqtt_root -- ENTER --> net_mqtt_info
    net_wifi_portal_reset -- ENTER --> confirm_reset_portal_login
    info_p6_factory_reset -- ENTER --> confirm_factory_reset
    ui_select_menu -- ENTER --> pack_selector
```
