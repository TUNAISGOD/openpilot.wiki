<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_GAP" param="LeadAccelResponseTF3" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# TF3 추종응답성

**메뉴:** 주행 제어 \> 크루즈·차간 \> 차간거리

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponseTF3 -->
<a id="LeadAccelResponseTF3"></a>

## TF3 추종응답성

`LeadAccelResponseTF3`

크루즈갭 3단계의 추종응답성입니다. -1은 공통값 사용, 0~5는 이 단계에만 적용합니다. 기본 TF가 같아도 반응을 다르게 설정할 수 있습니다. 공통값 또는 TF별 선택값을 정한 뒤 에코는 최대 2, 안전은 최대 3으로 적용합니다. 일반·고속은 선택값을 유지하며 더 낮은 값과 0은 올리지 않습니다. 저장값은 바꾸지 않습니다. 추가 여유의 유지 조건은 TF 거리(속도×TF＋정지거리)의 1.2배까지 적용하고, 1.2~1.5배에서 점차 해제합니다. 1.5배 이상에서는 앞차 속도와 관계없이 여유를 회수합니다. 감속 시작 거리를 별도로 기억하거나 정차 후 유지하지 않습니다.

<!-- CARROT:AUTO:BEGIN LeadAccelResponseTF3 -->
<!-- CARROT:AUTO:SOURCE facts="4e783dfcf8692d516574d8fec0bf6ed8e85386818d8c1d645b6c0c5eee0d3fa2" semantic="617501c2c26b581e9a4cc61d05c13b2a12622b2e882e4bd1d6302ab0b22b84b8" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** 공통값 사용 (`-1`)
- **범위:** 공통값 사용 (`-1`) ~ 5 최대 추종(시험) (`5`)
- **변경 단위:** `1`
- **선택지:** `-1` 공통값 사용, `0` 0 여유로운 추종, `1` 1 가장 완만함, `2` 2 완만한 추종, `3` 3 균형 추종, `4` 4 급한 추종, `5` 5 최대 추종(시험)
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 차간거리
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LeadAccelResponseTF3 -->

<!-- CARROT:MANUAL:BEGIN LeadAccelResponseTF3 -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END LeadAccelResponseTF3 -->

<!-- CARROT:SETTING:END LeadAccelResponseTF3 -->
