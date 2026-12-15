<!-- CARROT:GENERATED schema="1" locale="zh" group="TESLA_FEATURES" param="TeslaModelDesireSignals" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 特斯拉模型意图灯

**菜单:** 驾驶控制 \> 特斯拉专用 \> 特斯拉功能

---

<!-- CARROT:SETTING:BEGIN TeslaModelDesireSignals -->
<a id="TeslaModelDesireSignals"></a>

## 特斯拉模型意图灯

`TeslaModelDesireSignals`

独立且默认关闭的变道预测灯：需特斯拉自动转向灯、数据共享、横向控制激活、30km/h 以上、连续模型变道概率及新鲜 ONNX 虚线和相邻车道证据。可能提前或错误亮灯，不使用导航转弯预告，不实现掉头，也不增加转向权限。修改后重启，需封闭场地验证。

<!-- CARROT:AUTO:BEGIN TeslaModelDesireSignals -->
<!-- CARROT:AUTO:SOURCE facts="68265c2efff1d618091747f7fa513d22c587822d2fc1198ee3d359f0713e6add" semantic="bca04977c235f3a14fba9b7ea53e0b0d380d401a15291409e8f45d1bfb0bedc7" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 驾驶控制 \> 特斯拉专用 \> 特斯拉功能
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TeslaModelDesireSignals -->

<!-- CARROT:MANUAL:BEGIN TeslaModelDesireSignals -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END TeslaModelDesireSignals -->

<!-- CARROT:SETTING:END TeslaModelDesireSignals -->
