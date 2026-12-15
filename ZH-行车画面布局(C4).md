<!-- CARROT:GENERATED schema="1" locale="zh" group="DISP_BRIGHT" param="ShowModelView" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 行车画面布局(C4)

**菜单:** 显示 \> 亮度与视图

---

<!-- CARROT:SETTING:BEGIN ShowModelView -->
<a id="ShowModelView"></a>

## 行车画面布局(C4)

`ShowModelView`

选择 C4 行车画面的摄像头视频和车道线/行驶路径图形。车道线/路径图形包含前车标记。 不受亮度设置影响，行车中更改后约 5 秒内生效。 即使隐藏两者，速度和警告仍会显示。连接外部 HUD 时，优先遵循“外部 HUD 连接时本机摄像头”设置。

<!-- CARROT:AUTO:BEGIN ShowModelView -->
<!-- CARROT:AUTO:SOURCE facts="ce3637e9e811827bdd52500841cba0283138d80fb6f6574646817b3d60f838e2" semantic="c8040075196baa91f6b37ffa483d6e1197e44f8bd97dd6bfca9c50ab762b41de" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 0 摄像头 + 车道线/路径 (`0`)
- **范围:** 0 摄像头 + 车道线/路径 (`0`) ~ 3 隐藏两者 (`3`)
- **步长:** `1`
- **选项:** `0` 0 摄像头 + 车道线/路径, `1` 1 仅摄像头, `2` 2 仅车道线/路径, `3` 3 隐藏两者
- **菜单:** 显示 \> 亮度与视图
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ShowModelView -->

<!-- CARROT:MANUAL:BEGIN ShowModelView -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ShowModelView -->

<!-- CARROT:SETTING:END ShowModelView -->
