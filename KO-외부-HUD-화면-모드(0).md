<!-- CARROT:GENERATED schema="1" locale="ko" group="HUD_SCREEN" param="ClusterHudScreenMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 외부 HUD 화면 모드(0)

**메뉴:** 화면 표시 \> 외부 HUD \> 화면·카메라

---

<!-- CARROT:SETTING:BEGIN ClusterHudScreenMode -->
<a id="ClusterHudScreenMode"></a>

## 외부 HUD 화면 모드(0)

`ClusterHudScreenMode`

-1: 3D 전체화면 0: 기본(내비/주행 리포트) 1: 디버그 2: 디버그(시스템) 3: 디버그(그래프1) 4: 디버그(그래프2) 5: 주행 리포트 6: 외부 내비 전체화면 7: 주행화면 + 오른쪽 Nav 지도 Onroad P에서는 주차 화면, R에서는 EV6 제원의 후진 참고 화면을 우선 표시합니다. 다른 기어 또는 offroad에서는 기존 화면 모드로 돌아갑니다.

<!-- CARROT:AUTO:BEGIN ClusterHudScreenMode -->
<!-- CARROT:AUTO:SOURCE facts="a2ad8adce229b5c5c9e2f5b76ff97b4b0c00fafd71130984a33c62308cb53ce4" semantic="4454f6bc7bf3c1b0d27dc7adfae91475bc67670dc85dee7fee357a165b54433d" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** `0`
- **범위:** `-1` ~ `7`
- **변경 단위:** `1`
- **메뉴:** 화면 표시 \> 외부 HUD \> 화면·카메라
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterHudScreenMode -->

<!-- CARROT:MANUAL:BEGIN ClusterHudScreenMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ClusterHudScreenMode -->

<!-- CARROT:SETTING:END ClusterHudScreenMode -->
