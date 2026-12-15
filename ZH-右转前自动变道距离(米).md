<!-- CARROT:GENERATED schema="1" locale="zh" group="STEER_LANECHANGE" param="AutoTurnControlRightLaneChange" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 右转前自动变道距离(米)

**菜单:** 驾驶控制 \> 转向 \> 变道 (自动转向)

---

<!-- CARROT:SETTING:BEGIN AutoTurnControlRightLaneChange -->
<a id="AutoTurnControlRightLaneChange"></a>

## 右转前自动变道距离(米)

`AutoTurnControlRightLaneChange`

0米关闭，最大可设置2000米。最新导航明确确认为高速公路或汽车专用道路时使用设定距离；普通道路、道路类型未知或信息过期时使用设定值与500米中的较小值。设为2000米时，普通道路500米、高速公路2000米。不会仅凭车道数量判断高速公路。保留原有设置值。原开启设置在启动时转换为250米。附加于ATC模式1或2。车速至少10km/h时，距TBT右转或右侧分岔设定距离以内且尚未开始转弯时请求右转向灯。需要protocol-matched USB2CAN, BLE or Panda/SPAS、AutoBlinkerControl=2及LaneChangeNeedTorque=0。后方仅检查有效原车BSD警告，不使用角雷达距离。右侧目标车道的前方车辆当前距离及按相对速度预测3秒后的距离均须至少5米。前雷达故障或数据过期时不启动。请求前转向会重新确认条件，请求后驾驶员干预会取消。 低于30km/h开始的信号始终仅作显示；至少30km/h开始时才进入既有变道流程。右侧车道线到道路边缘须至少2.5米。 原生Kick也将至少30km/h启动且通过条件检查的ATC请求的实际灯光反馈交给既有变道判断。仅显示的信号和取消后的剩余闪烁仍不触发自动转向。保留4秒开始等待和原有取消条件，不保证最少闪烁次数。

<!-- CARROT:AUTO:BEGIN AutoTurnControlRightLaneChange -->
<!-- CARROT:AUTO:SOURCE facts="aa5272290cdc154027ff2286b0474502d8b84e09d6d3f19ddf4582d36ee6645c" semantic="8f6ea81a2e1d5cb313724bec122b94e8c060249fe1c4b7163989ef304bb0fb96" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `0m`
- **范围:** `0m` ~ `2000m`
- **步长:** `50`
- **显示单位:** `m`
- **菜单:** 驾驶控制 \> 转向 \> 变道 (自动转向)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoTurnControlRightLaneChange -->

<!-- CARROT:MANUAL:BEGIN AutoTurnControlRightLaneChange -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END AutoTurnControlRightLaneChange -->

<!-- CARROT:SETTING:END AutoTurnControlRightLaneChange -->
