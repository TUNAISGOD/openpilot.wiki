<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_DRIVE_MODE" param="MyDrivingModeAuto" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 드라이브모드: 자동

**메뉴:** 주행 제어 \> 크루즈·차간 \> 가속 성향 \> 드라이브 모드

---

<!-- CARROT:SETTING:BEGIN MyDrivingModeAuto -->
<a id="MyDrivingModeAuto"></a>

## 드라이브모드: 자동

`MyDrivingModeAuto`

0:수동, 1:일반↔안전, 2:에코↔안전. 정지차 접근은 빠르게 안전으로 전환하고 지속 서행도 안전으로 판단합니다. 정지 접근이 아닐 때 앞차 가속도가 1.0m/s²를 초과하는 상태가 약 0.5초 이어지면 복귀합니다. 그 외에는 3초간 흐름 회복이나 주행 중 앞차 없는 상태를 확인한 뒤 복귀합니다. 고속은 자동 선택하지 않습니다.

<!-- CARROT:AUTO:BEGIN MyDrivingModeAuto -->
<!-- CARROT:AUTO:SOURCE facts="e6ce6ced8552ad27a25a01c23aa27dca37e4bb5a942a1b9ce1d4a28ff9d34f43" semantic="0704a17d228794f4dfa2ce01cffbcaf023b513a0993d4106e62db6057ef8b025" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `0`
- **범위:** `0` ~ `2`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 가속 성향 \> 드라이브 모드
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END MyDrivingModeAuto -->

<!-- CARROT:MANUAL:BEGIN MyDrivingModeAuto -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END MyDrivingModeAuto -->

<!-- CARROT:SETTING:END MyDrivingModeAuto -->
