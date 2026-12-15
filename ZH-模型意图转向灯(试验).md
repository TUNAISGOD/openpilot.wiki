<!-- CARROT:GENERATED schema="1" locale="zh" group="INDICATOR_AUTO" param="ModelDesireIndicator" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 模型意图转向灯（试验）

**菜单:** 车辆与硬件 \> 转向灯控制 \> 自动点亮

---

<!-- CARROT:SETTING:BEGIN ModelDesireIndicator -->
<a id="ModelDesireIndicator"></a>

## 模型意图转向灯（试验）

`ModelDesireIndicator`

重复确认模型转弯或变道概率至少50%，且优于直行和反方向时显示转向灯。转弯至少10km/h，变道至少30km/h，并要求横向控制激活；不新增自动转向请求。 默认关闭，仅支持协议匹配的USB2CAN、BLE或Panda/SPAS输出及自动转向灯模式1或2；实车验证另行进行。 在30 km/h及以上，若模型最近两个预测时点对同一方向变道的概率均不低于65%，且测得的两侧车道线位置都显示车辆正在向该侧靠近，也可请求转向灯。仅有预测不会触发，也不请求转向。 预测触发后，若分叉处车道变宽，但模型意图与实际移动仍一致，则保持同一请求。意图减弱或反向时结束分叉保持；巡航 CANCEL 会立即解除保持请求。 模型转弯指示还要求同向转角至少15度及实际车身旋转至少3度/秒。行驶中转弯概率低于30%且方向盘在±10度内稳定0.4秒后结束保持。 当前变道概率触发也要求两侧实测边界在0.30至0.55秒内各向目标方向移动至少0.15米，且目标边界距离不超过1.5米，以抑制细小边界抖动和残留模型概率导致的指示。 支持的Panda/SPAS输出使用相同设置和判断，适用于ECAN上确认SPAS 0x165（24字节）、0x16A（32字节）及拨杆0x3C1（8字节）的摄像头SCC CAN-FD配置，不按车型名称限制。

<!-- CARROT:AUTO:BEGIN ModelDesireIndicator -->
<!-- CARROT:AUTO:SOURCE facts="4265b537ca7c56e0bb6f384895627fd32667e9204a0a9fe4561fbf93c8f475c5" semantic="65644213ad372348fe52351bdae9a58bf2d05b9875ad38acddee6847fbf95046" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 车辆与硬件 \> 转向灯控制 \> 自动点亮
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ModelDesireIndicator -->

<!-- CARROT:MANUAL:BEGIN ModelDesireIndicator -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ModelDesireIndicator -->

<!-- CARROT:SETTING:END ModelDesireIndicator -->
