<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_BUMP" param="AutoNaviSpeedBumpEndDistance" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 방지턱 감속 조기 종료 거리(200cm)

**메뉴:** 주행 제어 \> 속도·감속 \> 방지턱

---

<!-- CARROT:SETTING:BEGIN AutoNaviSpeedBumpEndDistance -->
<a id="AutoNaviSpeedBumpEndDistance"></a>

## 방지턱 감속 조기 종료 거리(200cm)

`AutoNaviSpeedBumpEndDistance`

외부 내비 연결 중에는 외부 내비의 남은 거리만 기준으로 해제하며, 미연결 시에는 순정 내비 거리를 사용합니다. 차량 순정 내비 또는 Carrot Navi가 보낸 방지턱의 남은 거리가 이 값 이하가 되면 방지턱 감속 제한을 먼저 해제합니다. 저장 단위는 cm이며 영미 단위 화면에서는 ft로 환산합니다. 0은 수신 지점까지 유지합니다. 지도상 방지턱 위치가 실제 위치보다 뒤에 있을 때 통과 후 속도 복원이 늦는 현상을 보정합니다. 값을 너무 크게 설정하면 실제 방지턱 전에 가속할 수 있습니다.

<!-- CARROT:AUTO:BEGIN AutoNaviSpeedBumpEndDistance -->
<!-- CARROT:AUTO:SOURCE facts="fcc918b5c9737b1baa8405824e2c9069fc635dda9a6ca0fe56d3fef37e3b49a0" semantic="edad75a8d7ae3f8ba8ba96ba86a1737317f442e168cc8df3e7e5978353daa2ce" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `200cm`
- **범위:** `0cm` ~ `5000cm`
- **변경 단위:** `10`
- **표시 단위:** `cm`
- **메뉴:** 주행 제어 \> 속도·감속 \> 방지턱
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoNaviSpeedBumpEndDistance -->

<!-- CARROT:MANUAL:BEGIN AutoNaviSpeedBumpEndDistance -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END AutoNaviSpeedBumpEndDistance -->

<!-- CARROT:SETTING:END AutoNaviSpeedBumpEndDistance -->
