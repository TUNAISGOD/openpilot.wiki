<!-- CARROT:GENERATED schema="1" locale="zh" group="INDICATOR_AUTO" param="ManualLaneChangeIndicator" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 手动变道转向灯（试验）

**菜单:** 车辆与硬件 \> 转向灯控制 \> 自动点亮

---

<!-- CARROT:SETTING:BEGIN ManualLaneChangeIndicator -->
<a id="ManualLaneChangeIndicator"></a>

## 手动变道转向灯（试验）

`ManualLaneChangeIndicator`

手动变道转向灯不再以左侧线色或中央线分类、右侧道路边缘间距限制点灯。仍要求车速至少5km/h、驾驶员意图、实际边界接近、有效车道宽度、连续性和近期目标线可信度，不请求自动转向。两秒内结束的接近请求后，独立确认的同向手动转弯可发出新请求；新的反向边界接近在双灯连续熄灭一秒后可重新确认。拨杆、反向灯、无效输入和取消仍优先，保留转向反馈隔离。接近中央线或驶向路外也可能点灯。 已有手动指示期间，若最近0.25秒内接近边界至0.5米以内，可等待最多0.25秒确认短暂回退。Panda/SPAS确认双侧车道同向重新分配后，沿用首次发送起至少两秒的保持，重新允许点灯的等待从确认跨线时计算。驾驶员反向转向、拨杆操作和无效输入仍立即取消。

<!-- CARROT:AUTO:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:AUTO:SOURCE facts="4759ef16c59f9098d4d4cfa07007602f99c72306c89f21dfabba79ccbe3d344d" semantic="b20f7293ec5aebfb73acb10a2c894d56e823e18bc090ba76856aa580eb14c3b4" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 车辆与硬件 \> 转向灯控制 \> 自动点亮
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ManualLaneChangeIndicator -->

<!-- CARROT:MANUAL:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ManualLaneChangeIndicator -->

<!-- CARROT:SETTING:END ManualLaneChangeIndicator -->
