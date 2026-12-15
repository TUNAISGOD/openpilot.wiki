<!-- CARROT:GENERATED schema="1" locale="zh" group="INDICATOR_OUTPUT" param="CanfdBlinkerKick" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Panda/SPAS 转向灯输出

**菜单:** 车辆与硬件 \> 转向灯控制 \> 输出设备

---

<!-- CARROT:SETTING:BEGIN CanfdBlinkerKick -->
<a id="CanfdBlinkerKick"></a>

## Panda/SPAS 转向灯输出

`CanfdBlinkerKick`

通过Panda使用车辆SPAS报文发送共用转向灯请求。默认关闭。支持ECAN上确认SPAS 0x165（24字节）、0x16A（32字节）及拨杆0x3C1（8字节）的摄像头SCC CAN-FD配置，不按车型名称限制。 自动点亮使用自动转向灯、手动变道转向灯、手动转弯转向灯及模型观察设置，与USB2CAN和BT2CAN共用启动、保持和结束判断。自动转向灯0关闭自动请求，保留蓝牙按钮的单次请求。 开启在下次OnRoad启动生效，关闭立即生效，需要更新后的Panda固件。开启会停止USB2CAN和BT2CAN输出，等待旧请求到期及独占输出权，。旧SPAS输出及驻车试验已删除。仅选择旧输出时，不会自动切换至新输出或USB2CAN/BT2CAN。在支持的车辆上手动开启此输出并重启后清除旧选择。 真实拨杆优先并终止自动输出。自动灯光反馈与转向请求隔离。共用请求结束后停止SPAS输出并恢复ECU默认会话，剩余闪烁时间取决于车辆。 保留已有输出和共用设置值。旧模型变道闪烁次数设置已移除，请使用共用设置。 手动变道和转弯正常提前完成时，Panda/SPAS从首次发送请求起至少保持2秒。实际拨杆操作、取消、输入或车道错误会立即结束请求。实际闪烁次数取决于车辆。 每次新请求前需确认10帧CRC正确且计数器连续的原车SPAS报文及新鲜中立拨杆；ECU暂停通信时仍需持续接收拨杆。仅CAN地址相同不代表兼容。

<!-- CARROT:AUTO:BEGIN CanfdBlinkerKick -->
<!-- CARROT:AUTO:SOURCE facts="f0a825929870d3326699cecc3d062374f191d9a2e5212506619ffaee21ca8e83" semantic="9b03562136de21a8f63c8df6942299b787675d81d64c8c36524d35c8e11ab88c" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 车辆与硬件 \> 转向灯控制 \> 输出设备
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdBlinkerKick -->

<!-- CARROT:MANUAL:BEGIN CanfdBlinkerKick -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CanfdBlinkerKick -->

<!-- CARROT:SETTING:END CanfdBlinkerKick -->
