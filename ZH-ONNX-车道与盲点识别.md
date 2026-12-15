<!-- CARROT:GENERATED schema="1" locale="zh" group="STEER_ONNX" param="ShareData" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ONNX 车道与盲点识别

**菜单:** 驾驶控制 \> 转向 \> ONNX 车道与盲点

---

<!-- CARROT:SETTING:BEGIN ShareData -->
<a id="ShareData"></a>

## ONNX 车道与盲点识别

`ShareData`

开启后在 comma 设备上识别车道类型。仅在单独开启 OnnxBsdEnabled 后运行摄像头 BSD；该开关默认关闭，并在已配置且模型估算宽度至少 2m 的左右区域间轮流检查。关闭本设置会停止视觉服务并保留车辆原有 BSD。即使已开启，也会等待 onroad 初始化及模型、CAN、Panda 就绪并稳定 0.5 秒后启动，无需启用巡航。Offroad 时停止，下次 onroad 重新等待。

<!-- CARROT:AUTO:BEGIN ShareData -->
<!-- CARROT:AUTO:SOURCE facts="459450eb0e36fa5aa24a48b8b62eabaa54b52dc5fec9b1b224933a9042a38ed2" semantic="0ea20987779bff6e6de29f186065d105a554022ef87fd4b93b59b42d499ee336" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 驾驶控制 \> 转向 \> ONNX 车道与盲点
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ShareData -->

<!-- CARROT:MANUAL:BEGIN ShareData -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ShareData -->

<!-- CARROT:SETTING:END ShareData -->
