<!-- CARROT:GENERATED schema="1" locale="ko" group="TESLA_FEATURES" param="TeslaAutoSpeedLimit" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Tesla 자동 속도 휠

**메뉴:** 주행 제어 \> Tesla 전용 \> Tesla 기능

---

<!-- CARROT:SETTING:BEGIN TeslaAutoSpeedLimit -->
<a id="TeslaAutoSpeedLimit"></a>

## Tesla 자동 속도 휠

`TeslaAutoSpeedLimit`

기본 꺼짐, 변경 후 전체 재시작. 추가 차량 CAN과 alpha 종제어가 있는 지원 Tesla에서 크루즈·carrotpilot 작동 중 차량 DAS 제한속도에 맞춰 설정속도를 1km/h 또는 1mph씩 조절합니다. 끄면 자동 휠 송신과 해당 Panda 권한을 설정하지 않으며 수동 휠은 유지됩니다. 기존 자동 활성화도 이제 이 설정을 켜야 합니다. 내비·Carrot 속도 제어 중에도 설정속도를 조절하며 실제 주행 목표에는 기존 내비 감속 제한을 유지합니다. 수동 휠은 자동 조절을 중지하고 1초 안에 반대 방향까지 돌리거나 해제·재진입하면 재개합니다. 브레이크·오래된 입력·응답 없음 보호는 유지하며 실차·도로 검증을 뜻하지 않습니다.

<!-- CARROT:AUTO:BEGIN TeslaAutoSpeedLimit -->
<!-- CARROT:AUTO:SOURCE facts="915f46aeed0acce727ae4bfbb6b923fb7bc2bf976ca45c8d03d8f34c45ba780d" semantic="7cf8d68622e7057fffed9a2c92aaa4cf80e187ea9e0f2dde2386de259b6ef2ef" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> Tesla 전용 \> Tesla 기능
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TeslaAutoSpeedLimit -->

<!-- CARROT:MANUAL:BEGIN TeslaAutoSpeedLimit -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END TeslaAutoSpeedLimit -->

<!-- CARROT:SETTING:END TeslaAutoSpeedLimit -->
