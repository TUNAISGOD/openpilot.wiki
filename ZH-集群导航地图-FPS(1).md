<!-- CARROT:GENERATED schema="1" locale="zh" group="HUD_BASIC" param="ClusterNaviMapFps" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 集群导航地图 FPS(1)

**菜单:** 显示 \> 外部HUD \> 基本

---

<!-- CARROT:SETTING:BEGIN ClusterNaviMapFps -->
<a id="ClusterNaviMapFps"></a>

## 集群导航地图 FPS(1)

`ClusterNaviMapFps`

0: 5 FPS 1: 10 FPS（默认） 2: 20 FPS 3: 30 FPS 此设置独立于 HUD FPS，地图比特率自动设置。 更改后外部导航应用会自动重新连接。

<!-- CARROT:AUTO:BEGIN ClusterNaviMapFps -->
<!-- CARROT:AUTO:SOURCE facts="c21ce13eb604a9224c90252f93c78e0498b81694a75ba1462be49ace54a55d2c" semantic="60a988eea43a59afc28a79f8db4eb165d0c12f35d06be7d5355a8d51c79c7451" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** 10 FPS (`1`)
- **范围:** 5 FPS (`0`) ~ 30 FPS (`3`)
- **步长:** `1`
- **选项:** `0` 5 FPS, `1` 10 FPS, `2` 20 FPS, `3` 30 FPS
- **菜单:** 显示 \> 外部HUD \> 基本
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterNaviMapFps -->

<!-- CARROT:MANUAL:BEGIN ClusterNaviMapFps -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ClusterNaviMapFps -->

<!-- CARROT:SETTING:END ClusterNaviMapFps -->
