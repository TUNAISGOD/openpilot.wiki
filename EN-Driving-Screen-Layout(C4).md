<!-- CARROT:GENERATED schema="1" locale="en" group="DISP_BRIGHT" param="ShowModelView" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Driving Screen Layout(C4)

**Menu:** Display \> Brightness & View

---

<!-- CARROT:SETTING:BEGIN ShowModelView -->
<a id="ShowModelView"></a>

## Driving Screen Layout(C4)

`ShowModelView`

Choose camera video and lane/path graphics on the C4 driving screen. Lane/path graphics include lead-vehicle markers. Applies regardless of brightness; changes while driving appear within about 5 seconds. Speed and alerts stay visible even when both are hidden. When an external HUD is connected, On-device Camera with External HUD takes precedence.

<!-- CARROT:AUTO:BEGIN ShowModelView -->
<!-- CARROT:AUTO:SOURCE facts="02748511a62d996890c32242f90fff3bb54fce7992fc78fd35152118166dbff6" semantic="c8040075196baa91f6b37ffa483d6e1197e44f8bd97dd6bfca9c50ab762b41de" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** 0 Camera + lanes/path (`0`)
- **Range:** 0 Camera + lanes/path (`0`) ~ 3 Hide both (`3`)
- **Step:** `1`
- **Options:** `0` 0 Camera + lanes/path, `1` 1 Camera only, `2` 2 Lanes/path only, `3` 3 Hide both
- **Menu:** Display \> Brightness & View
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ShowModelView -->

<!-- CARROT:MANUAL:BEGIN ShowModelView -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ShowModelView -->

<!-- CARROT:SETTING:END ShowModelView -->
