<!-- CARROT:GENERATED schema="1" locale="en" group="VEH_RADAR" param="EnableRadarTracks" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Enable radar tracks(0)

**Menu:** Vehicle & Hardware \> Radar

---

<!-- CARROT:SETTING:BEGIN EnableRadarTracks -->
<a id="EnableRadarTracks"></a>

## Enable radar tracks(0)

`EnableRadarTracks`

-2: VOACC vision-only test -1: Always use SCC without vision matching; vision if absent 0: Always use SCC range and relative speed; vision if absent 1: Match front radar without SCC; vision if it fails 2: Match front radar + low-speed SCC; vision if it fails 3: If front-radar vision matching fails, use SCC (not when front/corner radar place that body in another lane); vision if absent New vision requires prob \>= 0.40; all SCC association ignores lateral position Legacy Mando 32/64-slot variants are detected automatically

<!-- CARROT:AUTO:BEGIN EnableRadarTracks -->
<!-- CARROT:AUTO:SOURCE facts="0d5e1cdebc12922bf6a8ef02eebdd9de495b55302d6af450ec7937009f06f8be" semantic="0aab8f5fa0c29c37fd4b650cd2a25ffe0451f1c62b9f8fcbcb386721f8c81218" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** `0`
- **Range:** `-2` ~ `3`
- **Step:** `1`
- **Menu:** Vehicle & Hardware \> Radar
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END EnableRadarTracks -->

<!-- CARROT:MANUAL:BEGIN EnableRadarTracks -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END EnableRadarTracks -->

<!-- CARROT:SETTING:END EnableRadarTracks -->
