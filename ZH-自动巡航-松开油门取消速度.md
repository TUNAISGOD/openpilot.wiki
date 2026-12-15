<!-- CARROT:GENERATED schema="1" locale="zh" group="BASIC_AUTOCRUISE" param="AutoGasCancelSpeed" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 自动巡航: 松开油门取消速度

**菜单:** 驾驶控制 \> 启动·自动 \> 自动巡航

---

<!-- CARROT:SETTING:BEGIN AutoGasCancelSpeed -->
<a id="AutoGasCancelSpeed"></a>

## 自动巡航: 松开油门取消速度

`AutoGasCancelSpeed`

松开油门踏板时，当前速度低于设定值则取消巡航。

<!-- CARROT:AUTO:BEGIN AutoGasCancelSpeed -->
<!-- CARROT:AUTO:SOURCE facts="068961b579ca4eb58319f02aaf5d40f1890aff762acc2a10ec31284d3487f6c0" semantic="aab994319d3da1bd0b7c5e38cf40bbb3ef3f80f31d5b4b82ed25fedd8629bc6c" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `30km/h / mph (IsMetric)`
- **范围:** `0km/h / mph (IsMetric)` ~ `200km/h / mph (IsMetric)`
- **步长:** `5`
- **显示单位:** `km/h / mph (IsMetric)`
- **菜单:** 驾驶控制 \> 启动·自动 \> 自动巡航
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoGasCancelSpeed -->

<!-- CARROT:MANUAL:BEGIN AutoGasCancelSpeed -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END AutoGasCancelSpeed -->

<!-- CARROT:SETTING:END AutoGasCancelSpeed -->
