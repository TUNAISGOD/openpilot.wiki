<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_LONGTUNE" param="LongTuningKiV" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Long KiV(0)x0.001

**메뉴:** 주행 제어 \> 크루즈·차간 \> 가감속 튜닝

---

<!-- CARROT:SETTING:BEGIN LongTuningKiV -->
<a id="LongTuningKiV"></a>

## Long KiV(0)x0.001

`LongTuningKiV`

롱컨 적분게인(누적오차 보정)입니다. 현대·기아·제네시스의 일반 종방향 제어는 Ki 0으로 고정되며 이 설정이 표시되거나 적용되지 않습니다. 토요타·렉서스는 전용 제어기의 보정을 중복하지 않도록 공통 Ki=0으로 고정되며 이 설정을 숨기고 저장값을 적용하지 않습니다. 레이 EV 콤마페달 제어가 차량 식별에서 확인되면 이 설정을 표시하고 저장값을 속도 PID에 적용합니다. 저장 후 약 1초 이내에 반영됩니다. 실제 Ki는 저장값 ×0.001입니다.

<!-- CARROT:AUTO:BEGIN LongTuningKiV -->
<!-- CARROT:AUTO:SOURCE facts="5f257422a42d5be0954982f8708a196bffcf856c29b8b516a1d5cb112fc0bf8b" semantic="408a16f2cac3b273bfca7a6a8fe50a70b9f2aed1b3ad6042d70f49451eb04700" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `0`
- **범위:** `0` ~ `2000`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 가감속 튜닝
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LongTuningKiV -->

<!-- CARROT:MANUAL:BEGIN LongTuningKiV -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END LongTuningKiV -->

<!-- CARROT:SETTING:END LongTuningKiV -->
