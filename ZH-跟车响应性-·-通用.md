<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_GAP" param="LeadAccelResponse" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 跟车响应性 · 通用

**菜单:** 驾驶控制 \> 巡航与车距 \> 车距

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponse -->
<a id="LeadAccelResponse"></a>

## 跟车响应性 · 通用

`LeadAccelResponse`

车距级别选择使用通用值时应用。级别越低越从容，越高响应越快。0关闭加速增强，5为最大响应。所有响应级别均应用速度TF。 先确定通用值或车距专用值，再应用模式限制：节能最高2，安全最高3，普通和高速保留所选值。较低值和0不会提高，也不会改写保存的设置。 额外余量保持条件在TF距离（车速×TF＋停车距离）的1.2倍以内适用，在1.2至1.5倍之间逐步解除，达到1.5倍后无论前车速度如何都会回收余量。 不单独记忆制动开始时的车距，也不在停车后保持该距离。

<!-- CARROT:AUTO:BEGIN LeadAccelResponse -->
<!-- CARROT:AUTO:SOURCE facts="96dad32a91819da86008c0f01687670b561c8578d8b1d12891c94da646439469" semantic="07d3c663fc7463fdac399391e889179c17d15057d43123197d07d16380e0ac36" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 0 从容跟随 (`0`)
- **范围:** 0 从容跟随 (`0`) ~ 5 最大跟随（测试） (`5`)
- **步长:** `1`
- **选项:** `0` 0 从容跟随, `1` 1 最柔和, `2` 2 平缓跟随, `3` 3 均衡跟随, `4` 4 快速跟随, `5` 5 最大跟随（测试）
- **菜单:** 驾驶控制 \> 巡航与车距 \> 车距
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LeadAccelResponse -->

<!-- CARROT:MANUAL:BEGIN LeadAccelResponse -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END LeadAccelResponse -->

<!-- CARROT:SETTING:END LeadAccelResponse -->
