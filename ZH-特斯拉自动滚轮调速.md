<!-- CARROT:GENERATED schema="1" locale="zh" group="TESLA_FEATURES" param="TeslaAutoSpeedLimit" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 特斯拉自动滚轮调速

**菜单:** 驾驶控制 \> 特斯拉专用 \> 特斯拉功能

---

<!-- CARROT:SETTING:BEGIN TeslaAutoSpeedLimit -->
<a id="TeslaAutoSpeedLimit"></a>

## 特斯拉自动滚轮调速

`TeslaAutoSpeedLimit`

默认关闭，修改后需完整重启。支持的 Tesla 需额外车辆 CAN 及 alpha 纵向控制；巡航与 carrotpilot 已激活时，按原车 DAS 限速以每次1km/h或1mph调整巡航设定速度。关闭不配置自动滚轮发送及对应 Panda 权限，手动滚轮保留。此前自动启用的车辆现在也必须打开此开关。导航／Carrot 速度控制激活时仍调整设定速度，实际行驶目标仍受现有导航减速限制约束。手动滚轮暂停自动调速；1秒内先向一侧再向反侧滚动，或退出后重新激活可恢复。保留刹车、输入过期及无反馈保护；不代表实车或道路验收。

<!-- CARROT:AUTO:BEGIN TeslaAutoSpeedLimit -->
<!-- CARROT:AUTO:SOURCE facts="f767073f7c215b60d2c7e8afdeac25df5058a9a88de14e876cfe93190a422258" semantic="7cf8d68622e7057fffed9a2c92aaa4cf80e187ea9e0f2dde2386de259b6ef2ef" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 驾驶控制 \> 特斯拉专用 \> 特斯拉功能
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TeslaAutoSpeedLimit -->

<!-- CARROT:MANUAL:BEGIN TeslaAutoSpeedLimit -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END TeslaAutoSpeedLimit -->

<!-- CARROT:SETTING:END TeslaAutoSpeedLimit -->
