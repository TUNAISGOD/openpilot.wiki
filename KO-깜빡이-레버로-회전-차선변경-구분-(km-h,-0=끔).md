<!-- CARROT:GENERATED schema="1" locale="ko" group="INDICATOR_LEVER" param="BlinkerLatchedTurn" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 깜빡이 레버로 회전/차선변경 구분 (km/h, 0=끔)

**메뉴:** 차량·하드웨어 \> 깜박이 제어 \> 레버 동작

---

<!-- CARROT:SETTING:BEGIN BlinkerLatchedTurn -->
<a id="BlinkerLatchedTurn"></a>

## 깜빡이 레버로 회전/차선변경 구분 (km/h, 0=끔)

`BlinkerLatchedTurn`

현대 CAN-FD(0x3C1 레버 신호) 전용. 0이면 끔. 설정 속도 이하에서는 반만 밀어(원터치) 깜빡이가 켜짐-꺼짐-켜짐을 본 뒤 끝까지 걸면(고정) 좌/우회전, 그냥 고정하거나 원터치만 하면 차선변경으로 정하고, 레버가 원터치 위치에 있는 동안은 차선변경을 시작하지 않습니다(고정도 걸리기 전 약 0.1초 그 위치를 지나감). 설정 속도를 넘으면 레버를 고정해도 차선변경만 합니다.

<!-- CARROT:AUTO:BEGIN BlinkerLatchedTurn -->
<!-- CARROT:AUTO:SOURCE facts="be4bd6ac01bd1d7c143ee917c2c2d85850ddc0a20610ce087e801f5e5382bb56" semantic="76514ada656e4e01d74e337bcc01f3dc8948509aca88bc57278eade000b25502" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `0km/h`
- **범위:** `0km/h` ~ `80km/h`
- **변경 단위:** `5`
- **표시 단위:** `km/h`
- **메뉴:** 차량·하드웨어 \> 깜박이 제어 \> 레버 동작
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END BlinkerLatchedTurn -->

<!-- CARROT:MANUAL:BEGIN BlinkerLatchedTurn -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END BlinkerLatchedTurn -->

<!-- CARROT:SETTING:END BlinkerLatchedTurn -->
