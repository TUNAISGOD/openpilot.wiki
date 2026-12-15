<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_CURVE" param="VehicleNaviJunctionAssist" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 차량 내비 분기·합류부 주행 보조

**메뉴:** 주행 제어 \> 속도·감속 \> 커브·턴

---

<!-- CARROT:SETTING:BEGIN VehicleNaviJunctionAssist -->
<a id="VehicleNaviJunctionAssist"></a>

## 차량 내비 분기·합류부 주행 보조

`VehicleNaviJunctionAssist`

외부 내비가 연결되지 않고 순정 내비가 확인한 분기·합류 지점이 300m 이내일 때, 36km/h를 넘으면 최대 가속을 0.8m/s²로 제한합니다. 가속 페달을 밟으면 해제합니다. 차로변경이나 자동 추월 기능은 추가하지 않습니다.

<!-- CARROT:AUTO:BEGIN VehicleNaviJunctionAssist -->
<!-- CARROT:AUTO:SOURCE facts="468166cd89e8fb7e092455e186414d6072a437e3ee6bc45b01b572bf22faebb4" semantic="af8d63142093f468ba2da5049bd36818d6ccbb3f8111c7ec479ab8db3f336aa5" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 속도·감속 \> 커브·턴
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviJunctionAssist -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviJunctionAssist -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviJunctionAssist -->

<!-- CARROT:SETTING:END VehicleNaviJunctionAssist -->
