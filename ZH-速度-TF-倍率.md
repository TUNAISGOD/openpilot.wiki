<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_GAP" param="SpeedTFFactor" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 速度 TF 倍率

**菜单:** 驾驶控制 \> 巡航与车距 \> 车距

---

<!-- CARROT:SETTING:BEGIN SpeedTFFactor -->
<a id="SpeedTFFactor"></a>

## 速度 TF 倍率

`SpeedTFFactor`

100km/h 时的 TF 倍率：10=1.0倍（不变），20=2.0倍。停车时为1.0倍，随车速线性增加。不改变跟车响应性。

<!-- CARROT:AUTO:BEGIN SpeedTFFactor -->
<!-- CARROT:AUTO:SOURCE facts="dd84d839e3b840088453389e58804d2a24a18b88adeab0a940148b6f28cb26be" semantic="30e6f810d7c848cee9d2cd1418a796be2fceb37cc490d986d4fc0ca93177a33d" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** 1.0× (`10`)
- **范围:** 1.0× (`10`) ~ 3.0× (`30`)
- **步长:** `1`
- **选项:** `10` 1.0×, `11` 1.1×, `12` 1.2×, `13` 1.3×, `14` 1.4×, `15` 1.5×, `16` 1.6×, `17` 1.7×, `18` 1.8×, `19` 1.9×, `20` 2.0×, `21` 2.1×, `22` 2.2×, `23` 2.3×, `24` 2.4×, `25` 2.5×, `26` 2.6×, `27` 2.7×, `28` 2.8×, `29` 2.9×, `30` 3.0×
- **菜单:** 驾驶控制 \> 巡航与车距 \> 车距
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END SpeedTFFactor -->

<!-- CARROT:MANUAL:BEGIN SpeedTFFactor -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END SpeedTFFactor -->

<!-- CARROT:SETTING:END SpeedTFFactor -->
