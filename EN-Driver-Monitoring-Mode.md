<!-- CARROT:GENERATED schema="1" locale="en" group="VEH_DM" param="DriverMonitoringMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Driver Monitoring Mode

**Menu:** Vehicle & Hardware \> Driver Monitor

---

<!-- CARROT:SETTING:BEGIN DriverMonitoringMode -->
<a id="DriverMonitoringMode"></a>

## Driver Monitoring Mode

`DriverMonitoringMode`

0: Standard; 1: Experimental. Experimental mode may violate law; use only in controlled tests. Without a camera, base alerts are 15/30/45 seconds; experimental mode uses 30/60/90 on a verified empty straight road. Only the transition from no moving traffic to confirmed moving traffic starts 20 seconds of standard monitoring. Additional or continuously observed vehicles do not extend it; experimental monitoring resumes afterwards. During the hold, camera interaction grace, special forward-attention resets and detection relaxation are suspended, and previous grace ends. Camera mode 0 retains comma behavior. Camera mode 1 uses 10/16/26 seconds, or 20/32/52 on an empty road, with 20% wider head-pose tolerance. Driver/BT input resets monitoring and defers camera warnings for 45 or 90 seconds before camera monitoring starts. This also delays sleep, eye-closure and phone warnings. Two seconds of confident forward attention resets camera monitoring. Input cannot clear terminal alerts or lockout. Camera faults automatically select interaction monitoring. Mode 0 is not legal certification. Mode changes apply live at roughly half-second intervals without rebooting. Switching preserves accumulated monitoring time, warning counts and lockout, and ends the previous interaction grace and forward-attention streak. Original STEER\_TOUCH\_2AF input on Hyundai/Kia/Genesis CAN-FD, validated for layout, checksum, counter and freshness without a vehicle-name whitelist, resets interaction timing while held when camera monitoring is unavailable; healthy-camera mode 1 counts only a new contact. Healthy-camera mode 0 stays stock. Shared exception: in both modes with or without a camera, one continuous second of valid Park, standstill and disengaged status resets accumulated warnings and lockout. Zero speed or engagement OFF/ON alone cannot release it; re-engagement is manual.

<!-- CARROT:AUTO:BEGIN DriverMonitoringMode -->
<!-- CARROT:AUTO:SOURCE facts="f648453cc790a2b6c7965205e68225c393085d09f84f0c86c18ffe55206668e7" semantic="71597058dbc3a5673ec5c3fa80f182b7386309654371ebfdfcbf577dd83a765d" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** Standard (`0`)
- **Range:** Standard (`0`) ~ Experimental (testing only) (`1`)
- **Step:** `1`
- **Options:** `0` Standard, `1` Experimental (testing only)
- **Menu:** Vehicle & Hardware \> Driver Monitor
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END DriverMonitoringMode -->

<!-- CARROT:MANUAL:BEGIN DriverMonitoringMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END DriverMonitoringMode -->

<!-- CARROT:SETTING:END DriverMonitoringMode -->
