<!-- CARROT:GENERATED schema="1" locale="ko" group="INDICATOR_AUTO" param="ManualLaneChangeIndicator" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 수동 차선변경 깜박이(시험)

**메뉴:** 차량·하드웨어 \> 깜박이 제어 \> 자동 점등

---

<!-- CARROT:SETTING:BEGIN ManualLaneChangeIndicator -->
<a id="ManualLaneChangeIndicator"></a>

## 수동 차선변경 깜박이(시험)

`ManualLaneChangeIndicator`

수동 차선변경 자동깜박이는 좌측 차선 색상·중앙선 분류와 우측 로드에지 거리로 점등을 제한하지 않습니다. 5km/h 이상, 같은 방향 조향 의도와 실제 차선 접근, 차로 폭·경계 연속성·최근 차선 신뢰도 조건은 유지합니다. 자동조향은 요청하지 않습니다. 2초 이내 끝난 접근 신호 뒤에도 같은 방향의 실제 수동 턴을 별도로 확인해 새 요청을 만들며, 반대 방향의 새 차선접근은 연속 1초 소등 후 다시 확인할 수 있습니다. 운전자 레버·반대 램프·입력 오류·취소가 우선하며 자동조향 피드백 격리는 유지합니다. 중앙선 접근이나 도로 밖으로 움직이는 경우에도 표시될 수 있습니다. 기존 수동 점등 중 최근 0.25초 안에 경계 0.5m 이내까지 접근했다면, 경계가 잠깐 물러나는 현상을 최대 0.25초 확인합니다. 양쪽 차선의 같은 방향 재배정이 확인된 Panda/SPAS 요청은 기존 첫 송신 기준 최소 2초를 적용하고, 재점등 대기는 확인된 차선 넘김 시점을 기준으로 계산합니다. 실제 반대 조향·레버·입력 오류는 즉시 취소합니다.

<!-- CARROT:AUTO:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:AUTO:SOURCE facts="bc6b147aaebec8ef4b4b534140d0d6e582aeca07ee0698b26db2ed918361f884" semantic="b20f7293ec5aebfb73acb10a2c894d56e823e18bc090ba76856aa580eb14c3b4" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 차량·하드웨어 \> 깜박이 제어 \> 자동 점등
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ManualLaneChangeIndicator -->

<!-- CARROT:MANUAL:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ManualLaneChangeIndicator -->

<!-- CARROT:SETTING:END ManualLaneChangeIndicator -->
