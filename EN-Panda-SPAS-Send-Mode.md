<!-- CARROT:GENERATED schema="1" locale="en" group="INDICATOR_OUTPUT" param="CanfdBlinkerKickMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Panda/SPAS Send Mode

**Menu:** Vehicle & Hardware \> Indicator Control \> Output Device

---

<!-- CARROT:SETTING:BEGIN CanfdBlinkerKickMode -->
<a id="CanfdBlinkerKickMode"></a>

## Panda/SPAS Send Mode

`CanfdBlinkerKickMode`

How Panda/SPAS Indicator Output sends its blinker command. Default 1. 0: only after the parking ECU answers the pause request and its stock SPAS frames stop; no answer, no lamp (the IONIQ 5 PE did not answer). 1: piggyback. If the ECU does not answer, panda sends our SPAS frame right behind each stock SPAS frame, so the same id never starts at the same moment and does not collide. If the ECU answers, same as 0. - Cars and wiring: the same as Panda/SPAS Indicator Output. In mode 1, a confirmed unanswered probe can be reused for 60 seconds from that probe while stock SPAS reception and output ownership remain healthy, avoiding another 0.4s reply wait on the next request. Interrupted reception, a new ECU reply, lost ownership, changed settings or expiry require another probe. Mode 0 still requires an ECU reply; stock-frame synchronization and driver cancellation remain.

<!-- CARROT:AUTO:BEGIN CanfdBlinkerKickMode -->
<!-- CARROT:AUTO:SOURCE facts="dd16e946087dd51224e3210de5820b07915e361c650352e9bfb6cbd2df9f9c8e" semantic="39b365938614d9898789f1946499b9ea5fc7dc95d148705e3075f0890fc617d6" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** Allow piggyback (`1`)
- **Range:** ECU reply required (`0`) ~ Allow piggyback (`1`)
- **Step:** `1`
- **Options:** `0` ECU reply required, `1` Allow piggyback
- **Menu:** Vehicle & Hardware \> Indicator Control \> Output Device
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdBlinkerKickMode -->

<!-- CARROT:MANUAL:BEGIN CanfdBlinkerKickMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CanfdBlinkerKickMode -->

<!-- CARROT:SETTING:END CanfdBlinkerKickMode -->
