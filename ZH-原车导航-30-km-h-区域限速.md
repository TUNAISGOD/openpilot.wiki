<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_CAMERA" param="VehicleNaviSchoolZoneControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 原车导航 30 km/h 区域限速

**菜单:** 驾驶控制 \> 速度与减速 \> 测速摄像头

---

<!-- CARROT:SETTING:BEGIN VehicleNaviSchoolZoneControl -->
<a id="VehicleNaviSchoolZoneControl"></a>

## 原车导航 30 km/h 区域限速

`VehicleNaviSchoolZoneControl`

仅在外部导航未连接时应用。外部导航连接期间，即使没有当前引导项目也不使用原车导航。 收到已确认的原车导航 30 km/h 限速区域进入信号后，将目标车速限制在 30 km/h，直到收到离开信号。此实验功能也可能适用于非学校区域的 30 km/h 限速路段，目前尚不支持 PV5。

<!-- CARROT:AUTO:BEGIN VehicleNaviSchoolZoneControl -->
<!-- CARROT:AUTO:SOURCE facts="b169ebc79b89e43850a19206419ec6467311c63af3d7d202ba735992feafe4d1" semantic="15eb22197321d7512c27030134cd141a289a4cd2499931c4f1406a9fe2630761" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 驾驶控制 \> 速度与减速 \> 测速摄像头
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviSchoolZoneControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviSchoolZoneControl -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviSchoolZoneControl -->

<!-- CARROT:SETTING:END VehicleNaviSchoolZoneControl -->
