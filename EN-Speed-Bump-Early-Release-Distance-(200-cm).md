<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_BUMP" param="AutoNaviSpeedBumpEndDistance" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Speed Bump Early Release Distance (200 cm)

**Menu:** Driving \> Speed & Decel \> Speed Bump

---

<!-- CARROT:SETTING:BEGIN AutoNaviSpeedBumpEndDistance -->
<a id="AutoNaviSpeedBumpEndDistance"></a>

## Speed Bump Early Release Distance (200 cm)

`AutoNaviSpeedBumpEndDistance`

While external navigation is connected, release uses only its remaining distance; otherwise it uses stock-navigation distance. Release the speed-bump deceleration limit when the remaining distance from stock navigation or Carrot Navi is at or below this value. Stored in cm and displayed in ft in imperial mode; 0 keeps control until the received point. This compensates when the mapped bump lies behind the physical bump and speed recovery otherwise starts late. Setting it too high can allow acceleration before the actual bump.

<!-- CARROT:AUTO:BEGIN AutoNaviSpeedBumpEndDistance -->
<!-- CARROT:AUTO:SOURCE facts="25b0323cce69e06caf4984222c493c637ee81e9208f45fbff9ba5d6f66b7a74a" semantic="edad75a8d7ae3f8ba8ba96ba86a1737317f442e168cc8df3e7e5978353daa2ce" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `200cm`
- **Range:** `0cm` ~ `5000cm`
- **Step:** `10`
- **Display unit:** `cm`
- **Menu:** Driving \> Speed & Decel \> Speed Bump
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoNaviSpeedBumpEndDistance -->

<!-- CARROT:MANUAL:BEGIN AutoNaviSpeedBumpEndDistance -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END AutoNaviSpeedBumpEndDistance -->

<!-- CARROT:SETTING:END AutoNaviSpeedBumpEndDistance -->
