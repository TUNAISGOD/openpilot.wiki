<!-- CARROT:GENERATED schema="1" locale="en" group="TESLA_FEATURES" param="TeslaAutoSpeedLimit" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Tesla Automatic Speed Wheel

**Menu:** Driving \> Tesla \> Tesla Features

---

<!-- CARROT:SETTING:BEGIN TeslaAutoSpeedLimit -->
<a id="TeslaAutoSpeedLimit"></a>

## Tesla Automatic Speed Wheel

`TeslaAutoSpeedLimit`

Default OFF; full restart required. On supported Tesla with additional vehicle CAN and alpha longitudinal control, follows the vehicle DAS speed limit while cruise and carrotpilot are engaged, adjusting set speed by 1 km/h or 1 mph per step. OFF omits automatic wheel output and its Panda permission; manual scrolling remains. Previously automatic activation now also requires this switch. Set-speed adjustment continues during navigation/Carrot speed control; existing navigation slowdown limits still constrain the actual driving target. Manual scrolling pauses it; scroll in opposite directions within one second or disengage/re-engage to resume. Existing braking, stale-input and missing-feedback protections remain. Not vehicle or road acceptance.

<!-- CARROT:AUTO:BEGIN TeslaAutoSpeedLimit -->
<!-- CARROT:AUTO:SOURCE facts="1e6cb2e58b6fd205490f9ec79fc287367fc6ed21a33740959e8b9a06bbdcc370" semantic="7cf8d68622e7057fffed9a2c92aaa4cf80e187ea9e0f2dde2386de259b6ef2ef" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Tesla \> Tesla Features
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TeslaAutoSpeedLimit -->

<!-- CARROT:MANUAL:BEGIN TeslaAutoSpeedLimit -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END TeslaAutoSpeedLimit -->

<!-- CARROT:SETTING:END TeslaAutoSpeedLimit -->
