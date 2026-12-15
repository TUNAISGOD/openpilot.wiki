<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_LONGTUNE" param="LongTuningKiV" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Long KiV(0)x0.001

**Menu:** Driving \> Cruise & Gap \> Accel/Brake Tuning

---

<!-- CARROT:SETTING:BEGIN LongTuningKiV -->
<a id="LongTuningKiV"></a>

## Long KiV(0)x0.001

`LongTuningKiV`

Longitudinal integral gain for accumulated error correction. Standard Hyundai, Kia, and Genesis longitudinal control is fixed at Ki 0, so this setting is hidden and ignored on those vehicles. Toyota/Lexus fix the common Ki=0 to avoid duplicate correction before their dedicated controller; this setting is hidden and saved values are ignored. An identified Ray EV Comma Pedal configuration exposes this setting and applies the saved value to speed PID within approximately one second. Actual Ki is the stored value multiplied by 0.001.

<!-- CARROT:AUTO:BEGIN LongTuningKiV -->
<!-- CARROT:AUTO:SOURCE facts="afa4f04878a1aa65031d580537a083fd34bfdd1294fc64cefadf7e5611af1cb7" semantic="408a16f2cac3b273bfca7a6a8fe50a70b9f2aed1b3ad6042d70f49451eb04700" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `0`
- **Range:** `0` ~ `2000`
- **Step:** `1`
- **Menu:** Driving \> Cruise & Gap \> Accel/Brake Tuning
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LongTuningKiV -->

<!-- CARROT:MANUAL:BEGIN LongTuningKiV -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END LongTuningKiV -->

<!-- CARROT:SETTING:END LongTuningKiV -->
