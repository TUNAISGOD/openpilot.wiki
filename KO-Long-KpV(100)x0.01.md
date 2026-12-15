<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_LONGTUNE" param="LongTuningKpV" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Long KpV(100)x0.01

**메뉴:** 주행 제어 \> 크루즈·차간 \> 가감속 튜닝

---

<!-- CARROT:SETTING:BEGIN LongTuningKpV -->
<a id="LongTuningKpV"></a>

## Long KpV(100)x0.01

`LongTuningKpV`

롱컨 비례게인(오차 즉각 반응). 현대·기아·제네시스의 일반 종방향 제어는 Kp 1.0으로 고정되며 이 설정이 표시되거나 적용되지 않습니다. 토요타·렉서스는 전용 제어기의 보정을 중복하지 않도록 공통 Kp=0으로 고정되며 이 설정을 숨기고 저장값을 적용하지 않습니다. 레이 EV 콤마페달 제어가 차량 식별에서 확인되면 이 설정을 표시하고 저장값을 속도 PID에 적용합니다. 저장 후 약 1초 이내에 반영됩니다.

<!-- CARROT:AUTO:BEGIN LongTuningKpV -->
<!-- CARROT:AUTO:SOURCE facts="c6d5cab7f862f03eadcb2616f832d17d3218e07294107468f8bb2857c116bf8a" semantic="da83b19cd7c1eaed65e221d1571b66a8f33f00b0c83097c2f56007bccd5323c1" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `100`
- **범위:** `0` ~ `200`
- **변경 단위:** `5`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 가감속 튜닝
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LongTuningKpV -->

<!-- CARROT:MANUAL:BEGIN LongTuningKpV -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END LongTuningKpV -->

<!-- CARROT:SETTING:END LongTuningKpV -->
