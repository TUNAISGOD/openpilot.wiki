<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_CAMERA" param="VehicleNaviCanControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 车辆导航 CAN 减速应用模式

**菜单:** 驾驶控制 \> 速度与减速 \> 测速摄像头

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCanControl -->
<a id="VehicleNaviCanControl"></a>

## 车辆导航 CAN 减速应用模式

`VehicleNaviCanControl`

仅在外部导航未连接时应用。外部导航连接期间，即使没有当前引导项目也不使用原车导航。 选择何时使用原车导航 CAN 的摄像头和减速带实际距离进行减速。路径匹配是指 vNAVI 的未来事件与当前计算路线及路径一致。 0：禁用 1：摄像头和减速带始终应用 2：摄像头始终应用，减速带仅在路径匹配时应用 3：摄像头和减速带仅在路径匹配时应用 路径数据超过两秒未更新时按无路径处理。车辆直接确认的当前摄像头状态由 VehicleSpeedCameraControlMode 单独控制。PV5 直接确认的区间测速状态在模式 1～3 中保持有效。此为实验功能，请仅在已验证车辆上使用。 当前摄像头警告仅关联限速相同且距离较近的候选；若只有同限速的远处摄像头，则使用当前警告自身的虚拟距离。 支持 Kia EV4 的摄像头、减速带距离和路径信息。区间平均车速联动正在验证中。按路径应用的模式需要有效的当前路径信息。 接收相同原车导航距离格式的 Hyundai/Kia/Genesis CAN-FD 车辆均可使用，不按车型名称限制。GV80 上确认的备用接收地址沿用现有判断，包括路径条件和 PV5 当前测速警告确认条件。

<!-- CARROT:AUTO:BEGIN VehicleNaviCanControl -->
<!-- CARROT:AUTO:SOURCE facts="e02a79ad1dee086d6f4306f693c030114f2b563d6d58c02543f81976426bff40" semantic="46e04cbdffbabf1736dc81abe725d729e44ac49079375472dd29d8b6f632238a" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 禁用 (`0`)
- **范围:** 禁用 (`0`) ~ 摄像头和减速带按路径 (`3`)
- **步长:** `1`
- **选项:** `0` 禁用, `1` 摄像头和减速带始终应用, `2` 摄像头始终、减速带按路径, `3` 摄像头和减速带按路径
- **菜单:** 驾驶控制 \> 速度与减速 \> 测速摄像头
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCanControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCanControl -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviCanControl -->

<!-- CARROT:SETTING:END VehicleNaviCanControl -->
