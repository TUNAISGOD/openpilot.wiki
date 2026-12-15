<!-- CARROT:GENERATED schema="1" locale="zh" group="HUD_SCREEN" param="ClusterHudScreenMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 外部 HUD 画面模式(0)

**菜单:** 显示 \> 外部HUD \> 画面·摄像头

---

<!-- CARROT:SETTING:BEGIN ClusterHudScreenMode -->
<a id="ClusterHudScreenMode"></a>

## 外部 HUD 画面模式(0)

`ClusterHudScreenMode`

-1: 3D全屏 0: 默认(导航/驾驶报告) 1: 调试 2: 调试(系统) 3: 调试(图表1) 4: 调试(图表2) 5: 驾驶报告 6: 外部导航全屏 7: 驾驶画面 + 右侧Nav地图 Onroad 状态下，P 挡优先显示驻车画面，R 挡显示基于 EV6 尺寸的倒车参考图。其他挡位或 offroad 恢复原画面模式。

<!-- CARROT:AUTO:BEGIN ClusterHudScreenMode -->
<!-- CARROT:AUTO:SOURCE facts="3bd735c9ea5a8877b5bf6bdeb9a7d1c4f55af7bc1749f023e964fa1b1d1fbeae" semantic="4454f6bc7bf3c1b0d27dc7adfae91475bc67670dc85dee7fee357a165b54433d" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** `0`
- **范围:** `-1` ~ `7`
- **步长:** `1`
- **菜单:** 显示 \> 外部HUD \> 画面·摄像头
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterHudScreenMode -->

<!-- CARROT:MANUAL:BEGIN ClusterHudScreenMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ClusterHudScreenMode -->

<!-- CARROT:SETTING:END ClusterHudScreenMode -->
