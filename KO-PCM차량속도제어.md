<!-- CARROT:GENERATED schema="1" locale="ko" group="VEH_AUX" param="SpeedFromPCM" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# PCM차량속도제어

**메뉴:** 차량·하드웨어 \> 차량 보조

---

<!-- CARROT:SETTING:BEGIN SpeedFromPCM -->
<a id="SpeedFromPCM"></a>

## PCM차량속도제어

`SpeedFromPCM`

PCM 차량의 속도 제어 방식 0:커브/카메라 감속+롱컨 1:순정 설정속도 사용·버튼스패밍 안 함 2:커브/카메라 감속 3:Honda/Toyota (토요타·렉서스는 순정 설정속도 사용, 가감속 모드 전환 아님)

<!-- CARROT:AUTO:BEGIN SpeedFromPCM -->
<!-- CARROT:AUTO:SOURCE facts="4ecf0822287341163f431b103e6facadaa4663d80a4df0b13d03263d6d1eb6aa" semantic="826f2d40ddf5f91d56d0f427bee488abab5c3cb4e0d0c3487843d985b45560cc" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `2`
- **범위:** `0` ~ `3`
- **변경 단위:** `1`
- **메뉴:** 차량·하드웨어 \> 차량 보조
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END SpeedFromPCM -->

<!-- CARROT:MANUAL:BEGIN SpeedFromPCM -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END SpeedFromPCM -->

<!-- CARROT:SETTING:END SpeedFromPCM -->
