<!-- CARROT:GENERATED schema="1" locale="en" group="HUD_SCREEN" param="ClusterHudScreenMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# External HUD Screen Mode(0)

**Menu:** Display \> External HUD \> Screen & Camera

---

<!-- CARROT:SETTING:BEGIN ClusterHudScreenMode -->
<a id="ClusterHudScreenMode"></a>

## External HUD Screen Mode(0)

`ClusterHudScreenMode`

-1: 3D fullscreen 0: Default (navigation/driving report) 1: Debug 2: Debug (system) 3: Debug (graph1) 4: Debug (graph2) 5: Driving Report 6: External navigation fullscreen 7: Driving view + Nav map on right Onroad P prioritizes the parking screen; R shows a reverse reference based on EV6 geometry. Other gears and offroad restore the existing screen mode.

<!-- CARROT:AUTO:BEGIN ClusterHudScreenMode -->
<!-- CARROT:AUTO:SOURCE facts="d87a0de981abe5733884d1c9adcb546640b17ca0f8f8eea54c656c01eb36f4e9" semantic="4454f6bc7bf3c1b0d27dc7adfae91475bc67670dc85dee7fee357a165b54433d" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** `0`
- **Range:** `-1` ~ `7`
- **Step:** `1`
- **Menu:** Display \> External HUD \> Screen & Camera
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterHudScreenMode -->

<!-- CARROT:MANUAL:BEGIN ClusterHudScreenMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ClusterHudScreenMode -->

<!-- CARROT:SETTING:END ClusterHudScreenMode -->
