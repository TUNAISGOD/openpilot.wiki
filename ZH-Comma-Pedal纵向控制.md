<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_DEVICE" param="CommaPedalEnabled" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Comma Pedal纵向控制

**菜单:** 车辆与硬件 \> 设备硬件

---

<!-- CARROT:SETTING:BEGIN CommaPedalEnabled -->
<a id="CommaPedalEnabled"></a>

## Comma Pedal纵向控制

`CommaPedalEnabled`

允许在未配备ACC的车辆上通过Comma Pedal设备进行纵向控制。仅适用于CC\_ONLY\_CAR车辆，且车辆的Cruise ready必须关闭。Cruise ready开启时原厂巡航优先，无法使用Comma Pedal控制。

<!-- CARROT:AUTO:BEGIN CommaPedalEnabled -->
<!-- CARROT:AUTO:SOURCE facts="52fbfd486cb2c70e588edda2a559bcc4e10fda08634e2344e3940a2c079963f4" semantic="5cbde9f56254e3cc6a7304e4b3cf2da6b07f9ec7b1a494bfc3889cd0e17da671" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 车辆与硬件 \> 设备硬件
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CommaPedalEnabled -->

<!-- CARROT:MANUAL:BEGIN CommaPedalEnabled -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CommaPedalEnabled -->

<!-- CARROT:SETTING:END CommaPedalEnabled -->
