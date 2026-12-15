<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_CAMERA" param="AutoNaviRearCameraHoldDistance" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 후면단속 통과 후 유지 거리(m)

**메뉴:** 주행 제어 \> 속도·감속 \> 과속카메라

---

<!-- CARROT:SETTING:BEGIN AutoNaviRearCameraHoldDistance -->
<a id="AutoNaviRearCameraHoldDistance"></a>

## 후면단속 통과 후 유지 거리(m)

`AutoNaviRearCameraHoldDistance`

외부 내비가 후면 과속 또는 후면 신호·과속 카메라(TMAP 75/76)를 안내하면 카메라 지점을 지난 뒤 이 거리만큼 목표속도 제한을 유지합니다. 마지막 50m 접근에서 위치를 기억하며 안내가 사라지거나 다음 항목으로 바뀌어도 주행거리로 추적합니다. 단위는 m이며 0은 추가 유지를 끕니다. 값을 높이면 더 멀리까지 유지합니다. 정차 중에는 거리가 줄지 않습니다. 연결 종료·경로 이탈·내비 세션 변경 시 해제합니다. 순정 CAN의 후면 여부는 구분하지 못하므로 순정 경고에는 이 거리를 적용하지 않습니다. 카운트다운 종료는 속도 유지 종료와 다릅니다.

<!-- CARROT:AUTO:BEGIN AutoNaviRearCameraHoldDistance -->
<!-- CARROT:AUTO:SOURCE facts="ae859cd6cca9864184fb8c27543b592c6684cdc76e460d51313dcdde0e128434" semantic="dd3bce6a935a476d8b4677157550799b48abb73be3d7dfed2188ceed509fde7f" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `100m`
- **범위:** `0m` ~ `300m`
- **변경 단위:** `10`
- **표시 단위:** `m`
- **메뉴:** 주행 제어 \> 속도·감속 \> 과속카메라
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoNaviRearCameraHoldDistance -->

<!-- CARROT:MANUAL:BEGIN AutoNaviRearCameraHoldDistance -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END AutoNaviRearCameraHoldDistance -->

<!-- CARROT:SETTING:END AutoNaviRearCameraHoldDistance -->
