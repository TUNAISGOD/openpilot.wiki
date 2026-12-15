<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_CARROT" param="CruiseCoastingPercent" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 巡航滑行余量

**菜单:** 驾驶控制 \> 巡航与车距 \> Carrot巡航

---

<!-- CARROT:SETTING:BEGIN CruiseCoastingPercent -->
<a id="CruiseCoastingPercent"></a>

## 巡航滑行余量

`CruiseCoastingPercent`

0%保持原有控制。在超过设定速度时减弱巡航减速，接近余量上限时恢复减速。不提高设定速度，也不关闭SCC。仅在无前车、停车或外部速度控制介入的普通巡航中生效。

<!-- CARROT:AUTO:BEGIN CruiseCoastingPercent -->
<!-- CARROT:AUTO:SOURCE facts="aacd2e5d376a1f801269d875a1fec89f64c0c5abb8fef7f6ccb78bd179d0238f" semantic="9e7ec0cc19d4be87699aad493790df42abd5125510f4ee68a4722b620c403b7a" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `0%`
- **范围:** `0%` ~ `10%`
- **步长:** `1`
- **显示单位:** `%`
- **菜单:** 驾驶控制 \> 巡航与车距 \> Carrot巡航
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CruiseCoastingPercent -->

<!-- CARROT:MANUAL:BEGIN CruiseCoastingPercent -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CruiseCoastingPercent -->

<!-- CARROT:SETTING:END CruiseCoastingPercent -->
