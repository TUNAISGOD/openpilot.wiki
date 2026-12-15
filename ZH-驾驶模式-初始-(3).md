<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_DRIVE_MODE" param="MyDrivingMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 驾驶模式: 初始 (3)

**菜单:** 驾驶控制 \> 巡航与车距 \> 加速特性 \> 驾驶模式

---

<!-- CARROT:SETTING:BEGIN MyDrivingMode -->
<a id="MyDrivingMode"></a>

## 驾驶模式: 初始 (3)

`MyDrivingMode`

1: 节能 - 最大加速度×0.9，时间车距×1.1，前车响应最高2。 2: 安全 - 最大加速度×0.8，时间车距×1.2，前车响应最高3，并保留提前平缓减速的余量。 3: 普通 - 基本加速和车距，使用所选响应。 4: 高速 - 最大加速度×1.2，保留所选响应，禁用红绿灯停车。 不再叠加模式专用的加加速度调整，模式车距余量逐渐释放。较低响应值和0不会提高。

<!-- CARROT:AUTO:BEGIN MyDrivingMode -->
<!-- CARROT:AUTO:SOURCE facts="5335778b6201df72ae3a866c83a16bd6c106449cf9fce68781431cc7179ddbaf" semantic="6405b6142b9c6696548a67a172fbe0c6fcae9520e0055bb628b5ca3647987b6e" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `3`
- **范围:** `1` ~ `4`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 巡航与车距 \> 加速特性 \> 驾驶模式
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END MyDrivingMode -->

<!-- CARROT:MANUAL:BEGIN MyDrivingMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END MyDrivingMode -->

<!-- CARROT:SETTING:END MyDrivingMode -->
