# 콤마4 화면 읽는 법

[기능별 안내](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST) · [Jetson 모델 선택](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson) · [당근웹 지도](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) · [업데이트](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates)

**오른쪽 위에서 모델 이름을 확인하세요.** Jetson이 연결되면 이름 아래에 지연시간과 콤마4 상태가 나옵니다. `NOO` 배지는 모델용 경로 지도가 들어오는지 보여 줍니다.

이 그림은 콤마4 주행 화면의 배치를 재현한 **설명용 예시**입니다. 시각, 온도, 지연시간, 도로명과 배경은 가상입니다. 설정에 따라 시계, 디버그 정보, 배지의 위치와 크기가 달라질 수 있습니다.

## 현재 속도 아래의 주행 모드

콤마4 기본 화면(`mici`) 왼쪽에서 **속도 숫자 아래**를 보세요. 위쪽에 `CRUISE`, `Carrot` 또는 홀드 문구가 보여도 아래쪽 배지에서 현재 주행 모드를 읽을 수 있습니다. 예를 들어 아래 오른쪽 화면에서는 현재 속도 88, 설정 속도 100, 주행 모드 **고속**을 함께 확인할 수 있습니다.

![가상 예시 · 실제 주행 화면 아님. 콤마4의 속도 88과 CRUISE 아래에 빨간 고속 배지가 추가된 전후 비교와 녹색 연비, 주황색 안전, 흰색 일반, 빨간색 고속 예시](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-driving-mode-before-after.png)

**가상 예시 · 실제 주행 화면 아님** · 왼쪽은 변경 전, 오른쪽은 변경 후입니다. 아래 네 색은 비교용이며 실제 화면에는 한 번에 하나만 표시합니다.

| 배경색 | 한국어 | 영어 | 중국어 |
|---|---|---|---|
| 녹색 | 연비 | Eco | 经济 |
| 주황색 | 안전 | Safe | 安全 |
| 흰색 | 일반 | Normal | 普通 |
| 빨간색 | 고속 | Sport | 运动 |

- **주행 모드 선택**은 [크루즈·차간 → 가속 성향 → 드라이브 모드](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Settings)에서 합니다. 기본값은 일반(`MyDrivingMode=3`)이고 자동 전환은 기본 꺼짐(`MyDrivingModeAuto=0`)입니다. 배지 전용 설정은 없습니다.
- **배지가 사라지면** 콤마4가 마지막으로 받은 주행 계획의 시각과 유효 상태를 확인하세요. 수신 후 0~0.5초이고 `longitudinalPlan.myDrivingMode`가 1~4인 유효한 계획에서만 표시합니다. 시간이 지나거나 값이 잘못되면 숨기며, 새 계획이 들어오면 갱신합니다.
- 글자는 검은색이고 한국어·중국어 이외의 언어에서는 영어를 씁니다. 당근비전에서는 중국어 일반 모드가 `标准`으로 보일 수 있습니다. 빨간색 고속은 모드 이름이며 과속 경고로 쓰이지 않습니다. 전체 화면 경고의 우선순위는 유지합니다.
- 화면 예시는 배치 설명용입니다. 실기 글꼴의 아래 여백과 두 자리 속도에서의 정렬, 경고와 모드 전환 동시 표시는 실기 확인 전입니다. 순정 앞유리 HUD와 대형 HUD의 배치는 이번에 바꾸지 않았습니다.

[설치본 `dfb69066b`](https://github.com/TUNAISGOD/openpilot/commit/dfb69066b5b18a3cd5a111849a827ff62c388ab6) · [한국어 릴리스 노트](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-68fde29149abbcb3bbad650fe902e96283ad962e)

## Parallax 자동 전환

**모드 3에서는 왼쪽 현재 속도 위의 Carrot을 확인하세요.** 부팅 직후에는 꺼져 있습니다. LFA버튼작동모드를 2로 설정한 뒤 LFA를 짧게 눌렀다 떼면 대기하고, 다시 짧게 누르면 해제됩니다. 일반 크루즈는 별도로 켜야 합니다.

![가상 예시. 속도 42 위에 회색 Carrot이 보이며 오른쪽 위에는 PX 4.2.0이 표시됩니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-grid8-ready.png)

위 그림은 4.2.0 화면으로 대기 표시를 설명합니다. [V4.2.14의 모델 이름](#연결된-모델-확인)은 아래에서 확인할 수 있습니다.

**회색은 대기**입니다. 회전이나 분기를 감지해도 실제 제어 반영이 확인되기 전까지 회색입니다. 제어 정보가 늦어지거나 요청 구간이 달라지면 초록색 표시가 사라집니다.

| 작동 중 | 해제 |
|:---:|:---:|
| ![콤마4 가상 예시. 속도 42 위에 초록색 Carrot이 보입니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-px-auto.png) | ![콤마4 가상 예시. 해제하면 속도 42 위의 표시가 사라집니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-px-off.png) |
| 해당 구간에 Parallax 제안을 반영 중입니다. | LFA로 대기를 해제하면 표시가 사라집니다. |

브레이크 홀드와 소프트 홀드가 우선합니다. 차량·모델 정보가 오래되거나 연결이 바뀌어도 표시가 사라질 수 있습니다. 초록색 `CRUISE`는 당근크루즈 작동 표시입니다. 수동 모드 1·2에서도 나타날 수 있어 이 표시만으로 Parallax 조향 여부를 판단할 수 없습니다. 모드 3을 선택해도 PX가 연결되지 않으면 일반 당근크루즈가 작동할 수 있습니다.

모델 정보 지연이나 젯슨 연결 변경으로 모드 3 대기가 해제되면 자동으로 재개되지 않습니다. 연결이 정상으로 돌아온 뒤 LFA를 짧게 눌렀다 떼고 회색 `Carrot`이 다시 나타나는지 확인하세요. 색상만으로 조향이나 정차를 예상하지 마세요. [작동 조건과 설정](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson#당근크루즈모드와-lfa)

### 연결된 모델 확인

오른쪽 위 이름으로 젯슨에서 실제로 실행되는 모델을 확인합니다. 왼쪽 `Carrot`은 모드 3의 제안 반영 상태, 별도 `NOO` 배지는 경로 지도 입력 상태를 나타냅니다. 모델 이름만으로 조향이나 감속이 활성화됐는지 알 수 없습니다.

**Parallax V4.2.14**는 젯슨과 USB 연결을 확인한 뒤 `PX 4.2.14`로 표시합니다. 일반 Parallax에는 내비 경로 입력이 없습니다.

![가상 예시. P단 정차 상태에서 콤마4 오른쪽 위에 PX 4.2.14와 설명용 지연시간이 표시됩니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-grid8-px4214.png)

**Springbock NOO v8 r2**를 선택하면 오른쪽 위 이름이 **`SB NOO r2`**로 바뀝니다. USB 연결의 모델과 실행 프로필, 검증된 모델 정보와 현재 정책이 일치하고 새 프레임을 확인해야 표시됩니다. [서명 배포 7](https://github.com/TUNAISGOD/openpilot/releases/tag/nx4-jetson-7)부터 내부 Parallax 가중치가 V4.2.14로 바뀌었지만 화면 이름은 그대로입니다. [서명 배포 8](https://github.com/TUNAISGOD/openpilot/releases/tag/nx4-jetson-8)도 같은 모델입니다. 버전은 당근웹의 모델 이름 **Springbock NOO v8 r2 (PX V4.2.14)**에서 확인하세요.

![가상 예시. 콤마4의 P단 정차 화면 오른쪽 위에 초록색 SB NOO r2와 Latency -- ms가 보이고 그 아래에 별도 NOO 배지가 있습니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-grid8-noo-r2.png)

**설명용 가상 화면입니다.** 실제 주행 위치, 촬영 영상이나 차량 식별정보를 사용하지 않았습니다. 온도와 CPU 수치는 임의로 만든 값입니다. `Latency -- ms`는 다음 프레임에서 지연값을 기다리는 예시입니다. 실제 Orin의 r2 GPU 실행과 USB 왕복 지연은 아직 측정하지 못했습니다.

| 오른쪽 위 표시 | 주차 중 확인할 내용 |
|---|---|
| `LS2N A0` | LS2가 연결돼 있습니다. V4.2.14로 업데이트하면 이전 Parallax와 r2 선택이 풀리고 LS2로 돌아갑니다. 콤마4와 젯슨 중 한쪽만 업데이트됐을 때도 LS2만 쓸 수 있습니다. 다른 모델을 쓰려면 [젯슨 모델 선택](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson#nx4-ccnc와-grid8-모델-선택)에서 직접 전환하세요. |
| `jetSON READY` | 실제 실행 모델 확인을 기다리는 상태입니다. USB와 CCNC 연결, [당근웹 업데이트 결과](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates#평소-업데이트)를 확인하세요. |
| `PX 4.2.14` | 단독 Parallax V4.2.14 실행이 확인됐습니다. 내비 경로는 받지 않습니다. |
| `SB NOO r2` | r2 실행이 확인됐습니다. 아래의 `NOO` 색으로 지도 입력 상태를 따로 확인하세요. |
| `SB NOO v8` | 구형 분리형 모델입니다. r2 설치가 끝나면 해당 모델이 목록에서 사라집니다. |

<details>
<summary>이전 배포의 PX 4.2.12, PX 4.2.11, PX 4.2.9, PX 4.2.1, SB NOO v8 화면과 비교</summary>

![이전 배포 가상 예시. 콤마4 오른쪽 위에 PX 4.2.12가 표시됩니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-grid8-px4212.png)

![이전 배포 가상 예시. 콤마4 오른쪽 위에 PX 4.2.11이 표시됩니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-grid8-px4211.png)

![이전 배포 가상 예시. 콤마4 오른쪽 위에 PX 4.2.9가 표시됩니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-grid8-px429.png)

![이전 배포 가상 예시. 콤마4 오른쪽 위에 PX 4.2.1이 표시됩니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-grid8-px421.png)

![이전 배포 가상 예시. 콤마4 오른쪽 위에 SB NOO v8이 표시되고 아래에 초록 NOO 배지가 보입니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-grid8-noo.png)

</details>

## 깜빡이와 사각지대 안내

**Parallax가 조향하는 동안 한쪽 깜빡이를 켜면 콤마4가 신호를 읽었다고 화면 위쪽에 알려 줍니다.** 화면에는 소문자로 `blinker seen`이라고 나옵니다. 켠 쪽 사각지대에 차가 감지되고 속도가 30km/h 이상이면 주황색 `car in blindspot`으로 바뀝니다.

| 왼쪽 깜빡이 | 오른쪽 깜빡이 |
|:---:|:---:|
| ![콤마4 가상 예시. 화면 왼쪽 위에 초록색 왼쪽 화살표가 보이고 그 옆에 blinker seen 문구가 시계와 PX 4.2.14 배지 위에 겹쳐 나옵니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-blinker-left.png) | ![콤마4 가상 예시. 화면 오른쪽 위에 초록색 오른쪽 화살표가 보이고 왼쪽에 blinker seen 문구가 겹쳐 나옵니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-blinker-right.png) |

**켠 쪽 사각지대에 차가 있을 때**

![콤마4 가상 예시. 왼쪽 깜빡이를 켠 상태에서 화면 위쪽이 주황색으로 바뀌고 왼쪽에 차량 두 대 모양의 사각지대 아이콘, 오른쪽에 car in blindspot 문구가 나옵니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-blinker-blindspot.png)

**가상 예시**입니다. 배경, 속도, 시각, 온도와 지연시간은 만든 값이며 실제 주행 위치나 영상을 쓰지 않았습니다. 실제 기기에서는 글자 굵기나 간격이 조금 다를 수 있습니다.

| 표시 | 뜻 | 뜻하지 않는 것 |
|---|---|---|
| `Blinker seen` | 깜빡이 신호를 읽었습니다. | 차로 변경 승인, 옆 차로가 비었다는 확인 |
| `Car in Blindspot` | 켠 쪽 사각지대에 차가 감지됐습니다. | 문구가 사라졌으니 안전하다는 확인 |

### 뜨는 조건

- Parallax 조향이 실제로 반영되고 있어야 합니다. [모드 3](#parallax-자동-전환)에서 대기 중이거나 속도만 제어할 때는 뜨지 않습니다.
- 한쪽 깜빡이만 켜져 있어야 합니다. 비상등에는 반응하지 않습니다.
- 다른 알림이 없어야 합니다. 기존 차로 변경 안내나 경고가 있으면 그 알림이 우선합니다.
- 차량·제어·모델 정보가 모두 0.15초 이내의 최신 값이어야 합니다. 조건이 하나라도 풀리면 바로 사라집니다.

**30km/h 미만에서는 사각지대에 차가 있어도 `Blinker seen`이 뜰 수 있습니다.** 문구와 관계없이 거울과 고개를 돌려 옆 차로를 직접 확인하세요.

문구는 기존 차로 변경 안내처럼 시계, 배지 등 위쪽 정보 위에 겹쳐 그려집니다. 알림이 떠 있는 동안 오른쪽 아래 운전자 카메라 미리보기는 잠시 나오지 않습니다. 기존 알림에서도 같으며 운전자 모니터링은 계속 작동합니다.

콤마4 본체에 자동으로 적용되며 따로 켤 설정은 없습니다. 차로 변경 시작 조건과 사각지대 차단, [ATC 사각지대 경고음](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving#사각지대-경고음은-언제-들리나요)은 바뀌지 않았습니다. 실제 기기에서 보이는 시점과 가독성은 아직 확인하지 않았습니다.

[이 표시를 추가한 설치본 `fdb13ce12`](https://github.com/TUNAISGOD/openpilot/commit/fdb13ce12783a7ad2915bf86fb8c4422e1ca1676) · [한국어 릴리스 노트](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-8c1abf0793e64ed0f2ae5c80d34a28790c7be3d3)

## 콤마4 기본 화면에서 감속 확인

**초록색 설정 속도 바로 오른쪽에서 첫 줄은 제한 사유, 그 아래 숫자는 목표 속도입니다.** 예를 들어 `Vturn` 아래에 `70`이 뜨면 전방 비전이 본 커브 때문에 목표 속도가 70km/h로 제한됐다는 뜻입니다. 현재 속도는 왼쪽의 큰 흰색 숫자이고 설정 속도는 녹색 아크 아래 숫자입니다.

![콤마4 속도 패널 가상 예시 여덟 장면. 주황색 Vturn 70은 감속 중일 때와 Parallax·앞차 추종·속도 유지 중에 모두 설정 속도 100 바로 오른쪽에 보입니다. Ramp 60과 cam 80은 순정 내비에서 보라색, 외부 내비에서 주황색으로 같은 자리에 나옵니다. 아래 줄에는 보라색 Curve 70과 주황색 Turn 35가 있습니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-decel-hud.png)

**가상 예시**로 만든 여덟 장면입니다. 그림 속 속도는 설명용이며 차량의 기본 설정값이 아닙니다. 콤마4 본체의 기본 주행 화면에 자동 적용되며 새로 켤 설정은 없습니다.

| 위쪽 영문 | 뜻 | 색으로 읽는 방법 |
|---|---|---|
| `Vturn` | 전방 비전으로 계산한 커브 | 주황색. 외부 내비와 같은 색이므로 영문을 확인하세요. |
| `Ramp` | 연결로·램프 | 순정 내비는 보라색, 외부 내비는 주황색 |
| `Curve` | 내비가 알려 준 커브 | 순정 내비는 보라색, 외부 내비는 주황색 |
| `Turn` | 회전·유턴 안내 | 순정 내비는 보라색, 외부 내비는 주황색 |
| `ATC` | 회전 제어와 관련된 제한 | 순정 내비는 보라색, 외부 내비는 주황색 |
| `NAVI` | 외부 경로나 다음 안내 지점에 따른 제한 | 주황색 |
| `cam` | 카메라 제한 속도 | 순정 내비는 보라색, 외부 내비는 주황색 |

하단의 보라색 `vNAVI`와 주황색 `NAVI`·`NAVER`·`TMAP`은 어느 내비가 안내하는지 보여 줍니다. `vNAVI`와 `NAVI`는 시작 위치와 글자 크기가 같고 색만 다릅니다. 하단에 `vNAVI`가 있어도 전방 비전이 속도를 정하면 위에는 주황색 `Vturn`이 뜹니다.

### `HDA cam`이 `cam`으로 바뀌었습니다

순정 내비 카메라도 외부 내비와 똑같이 `cam`으로 표시합니다. **보라색 `cam`은 순정 내비, 주황색 `cam`은 외부 내비**입니다. 나머지 문구는 그대로입니다.

- 순정 내비의 `HDA section`(구간 단속), `HDA bump`(방지턱), `HDA school`(어린이보호구역)
- 네이버 연동의 `N cam`, 구형 티맵 연동의 `T cam`
- 큰 화면 HUD와 [당근비전](#7-당근비전과-미니-hud의-감속-이유)에 나오는 `HDA cam`

### 사유가 보이는 조건

**이 칸은 "지금 감속 중"이 아니라 "설정 속도보다 낮은 제한이 걸려 있음"을 뜻합니다.** 이전에는 주행 보조가 그 제한 때문에 실제로 감속할 때만 보여서, 당근비전에는 `VTURN`이 뜨는데 콤마4에는 없는 경우가 있었습니다.

| 상황 | 이전 | 지금 |
|---|---|---|
| Parallax 개입 중, 실험 모드 | 숨김 | 표시 |
| 앞차, 종단간 모델이나 정지 계획이 속도를 정할 때 | 숨김 | 표시 |
| 제한 속도로 유지하거나 그보다 느리게 달릴 때 | 숨김 | 표시 |
| 주행 보조가 켜진 채 가속 페달을 밟거나 정차했을 때 | 숨김 | 표시 |
| 제한이 설정 속도와 같거나 더 높을 때 | 숨김 | 숨김 |

### 사유 칸이 비어 있을 때

- 주행 보조가 꺼져 있거나 주행 기어가 아닐 때, 주차 브레이크를 걸었을 때, 차량 신호가 끊겼을 때는 표시하지 않습니다. 제한 정보가 1초 넘게 갱신되지 않아도 지웁니다.
- 앞차 추종만으로는 문구가 뜨지 않습니다. 제한과 상관없이 앞차 때문에 감속할 때는 비어 있습니다.
- 외부 내비가 안내하는 동안에는 순정 내비의 `Ramp`·`Turn`·`Curve`를 숨깁니다. `Vturn`은 계속 나올 수 있습니다.
- 제한이 여러 개면 가장 낮은 것 하나만 나옵니다. `cam`과 `Vturn`이 동시에 뜨지는 않습니다.

사유가 없어도 차가 감속할 수 있으므로 실제 속도와 주변 상황을 직접 확인하세요.

### 숫자와 녹색 아크

제한 사유는 설정 속도 바로 옆의 폭 58px 칸에 들어갑니다. 이전에는 기어 위 칸에 있었으며 `Vturn` 기준으로 69px 왼쪽으로 옮겼습니다. 한 칸만 들어가는 좁은 화면에서는 지금처럼 기어 위에 나옵니다. 사유 글꼴은 22px에서 칸에 맞춰 조정하고, 두 자리 목표 속도와 평상시 설정 속도는 40px 높이 안에 맞춥니다. 긴 글자나 세 자리 숫자는 더 작아질 수 있습니다. 현재 속도의 가로 공간은 약 155px에서 137px로 줄었습니다.

설정 속도는 목표 속도보다 약 8px 아래에 놓입니다. 녹색 아크 양 끝의 중앙은 설정 속도와 맞고, 원본 그림에서 오른쪽으로 기운 작은 화살표는 중심보다 약 6–7px 오른쪽에 보입니다. 분기 안내의 검은 그림자와 아크 위쪽은 가깝습니다. 실제 콤마4의 시인성과 주행 중 표시 시점은 아직 확인하지 않았습니다.

[이 화면을 적용한 설치본 `1ad80a371`](https://github.com/TUNAISGOD/openpilot/commit/1ad80a3711582c2eca0ba5f6358dfc89ff7dd80a) · [한국어 릴리스 노트](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-1f186a7b175d2cd9f829bcffc23cf2362a26ac4d) · [이전 화면의 릴리스 노트](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-ccb139f344e09f6977e2b59257073a78cb653234) · [감속 조건과 설정](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving#순정-내비-감속이-작동하는-조건)

## 차간거리 기준선과 P단 화면

**앞차를 따라갈 때 흰 선은 종방향 제어가 목표로 삼는 거리를 천천히 따라갑니다.** 앞차가 없으면 차간 단계와 내 차 속도로 계산한 기준 거리로 돌아옵니다. 크루즈를 꺼도 D·N·R단의 도로 화면에서는 선이 유지됩니다. P단에서는 선과 주변 차량 표시를 숨기고 이전 거리 기록을 지웁니다.

![가상 예시 여섯 장면. 같은 시속 60km에서 앞차를 추적할 때는 14m, 앞차가 없으면 약 20.7m에 흰 선이 보입니다. 아래쪽 순정 계기판은 크루즈 중 파란 링, 해제 후 흰 링을 요청합니다. P단에서는 선과 링, 주변 차량이 사라집니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/gap-line-gears.png)

**가상 예시**입니다. 아래쪽 세 장면은 `CcncClusterDisplay=1`일 때 콤마4가 보내는 신호를 그렸습니다. 앞차가 없을 때 투싼 NX4 계기판과 앞유리 HUD가 링을 실제로 그리는지는 확인하지 못했습니다.

### 선의 위치

- **앞차가 있고 목표거리가 유효할 때**는 `desiredDistance`를 사용합니다. 같은 차간 단계와 속도에서도 앞차에 따라 선의 위치가 달라집니다.
- **앞차가 없거나 목표가 0 이하 또는 잘못된 값일 때**는 아래 기준 거리를 씁니다. 추적 중에 신호가 끊기면 마지막 유효 시점부터 최대 0.20초 동안 직전 표시를 유지한 뒤 기준 거리 쪽으로 이동합니다.
- **끼어들기나 단계 전환** 때는 선이 한 번에 뛰지 않게 이동을 제한합니다. 시정수는 0.40초, 연속 표시의 최대 이동 속도는 16m/s입니다. 목표 표시 범위는 설정한 정지 거리부터 204.5m까지입니다.

```text
기준 거리(m) = 정지 거리(StopDistanceCarrot) ÷ 100 + 현재 속도(m/s) × 선택한 단계의 차간 시간(TFollowGap1~4) ÷ 100
```

정지 거리 400cm, 2단계 100(1.00초)이면 정차 중 4m, 36km/h에서 14m, 60km/h에서 약 20.7m, 100km/h에서 약 31.8m입니다. 설명용 값이며 권장 설정이 아닙니다.

**이 선으로 제동 시점을 판단하지 마세요.** 앞차까지의 실측 거리나 충돌 경고를 나타내지 않습니다. 주행 기록을 재생한 세 사례에서 목표 변화의 90%에 도달할 때까지 표시가 약 0.40~2.13초 더 걸렸습니다. 이 처리는 화면에만 적용합니다.

- 설정을 바꾸면 약 1초 뒤에 반영됩니다. 값이 없거나 잘못되면 정지 거리 550cm, 단계별 110·120·140·160으로 계산합니다.
- 휴대전화 외부 HUD는 기준 거리를 계산할 때 위 기본값을 사용합니다.
- 콤마4 기본 화면에는 이 선이 없습니다.

### P단의 콤마4 화면

![콤마4 가상 예시. D단에서 정차하면 앞차에 빨간 테두리, 옆 차량에 속도 36이 표시됩니다. P단에서는 테두리와 속도 숫자가 사라지고 카메라 영상은 그대로입니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-park-hide.png)

**가상 예시**입니다. 카메라에 찍힌 차는 그대로 보이고, 그 위에 그리던 테두리와 속도 숫자만 숨깁니다. 표시가 없다고 주변에 차가 없는 것은 아니니 출발하기 전에 직접 확인하세요.

| 화면 | 설정 | P단에서 |
|---|---|---|
| 외부 클러스터·대형 HUD | 따로 없음 | 흰 선과 차량 숨김 |
| 당근비전 | [`ShowPathEnd`](#당근비전의-동적-추종거리)는 흰 선만 켜고 끕니다. | 흰 선과 차량 상자 숨김 |
| 콤마4 기본 화면 | 따로 없음 | 앞차 테두리와 주변 차량 속도 숨김 |
| 순정 계기판 | [`CcncClusterDisplay`](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving#ccnc-계기판과-hud) 1에서만 적용 | 링과 차량 신호를 비움. 경고·차선·표지판은 유지 |

실차에서 P단과 D단을 바꿀 때 표시가 바뀌는 시간은 재지 않았습니다. [이 화면을 적용한 설치본 `38187677a`](https://github.com/TUNAISGOD/openpilot/commit/38187677a36992c5fd4d6a6074625d0b15e32e27) · [한국어 릴리스 노트](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-8f7e21f642436e900ac9190b8a539bf4a05efd3c)

## VISION 카드

콤마4 mici 주행 화면 오른쪽 아래에서 카드 상단의 상태와 그 아래 왼쪽(`L`)·오른쪽(`R`) 차선을 따로 읽으세요. CCNC 차선 표시나 차선 변경 차단을 하나라도 켜면 카드가 제어용 차선 값(`xiaogeVision.lane.valid`) 대신 표시 전용 인식 결과(StripNet)를 기준으로 상태를 정합니다.

**VISION 작동(ON)은 표시용 인식 결과가 최신이라는 뜻입니다. 제어용 차선이 유효하다는 뜻이나 차선 변경이 허용된다는 뜻이 아닙니다.** CCNC 사용 중에는 제어용 차선이 계속 무효일 수 있습니다.

| 상황 | 카드 상태 | 차선 표시 |
|---|---|---|
| CCNC 사용 중 양쪽 차선 확인 | 작동(ON) | 좌우 각각 실선 또는 점선 |
| 한쪽 차선만 확인 | 작동(ON) | 확인한 쪽은 차선 종류, 나머지는 `?` |
| 차선 변경 차단만 켜고 최신 결과에서 양쪽 모두 미확인 | 작동(ON) | `L ? R ?` |
| 표시용 결과가 500ms를 넘었거나 시각이 비정상 | 지연(STALE) | `L ? R ?` |
| 첫 수신 전 | 대기(WAIT) | `L ? R ?` |
| CCNC 두 설정 모두 끔 | 기존 상태 판단 유지 | 기존 표시와 동일(4초 제한 유지) |

아래는 카드만 확대한 **가상 예시**입니다. 위쪽의 작동·지연은 차선 인식 결과의 상태입니다. 아래쪽의 BSD 대기는 사각지대 감지 상태로, 두 예시에서 같습니다.

| 왼쪽 실선만 확인 | 표시용 결과 만료 |
|:---:|:---:|
| ![VISION 작동(ON) 가상 예시. 청록색 작동 아래 L은 흰 실선, R은 물음표입니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-vision-card-on.png) | ![VISION 지연(STALE) 가상 예시. 노란색 지연 아래 L과 R 모두 물음표입니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-vision-card-stale.png) |

### 표시가 잠깐 달라질 때

- 좌우 차선은 각각 500ms가 지나면 만료됩니다. 한쪽이 만료되고 반대쪽도 미확인이면 다음 결과가 올 때까지 지연(STALE)이 잠깐 보일 수 있습니다.
- 시각이 0이거나 미래인 결과, 시계가 거꾸로 간 경우는 거부합니다. 만료되거나 시각이 비정상인 결과는 새 결과가 오기 전까지 다시 작동으로 표시되지 않습니다.
- 결과가 `A → B → A`처럼 순서가 뒤바뀌어 도착하면 500ms 이내의 이전 차선이 다시 보일 수 있습니다. 화면 표시에만 영향을 줍니다.
- 설정 변경 직후 최대 0.5초 동안 카드와 xiaoge의 판단이 다를 수 있습니다.

**실기 미검증** · PC 단위 시험과 주행 로그 분석까지 진행했습니다. 콤마4 설치, 실제 화면과 주행 동작은 확인하지 않았습니다.

## 분기와 합류 때 DM 화면 옆에 무엇이 보이나요?

**오른쪽 아래 운전자 모니터링(DM) 영상과 그 아래 상태 문구를 한 칸으로 확보했습니다.** 커브·램프 속도는 설정 속도 바로 오른쪽에 나옵니다. NOO 배지는 DM 위에 놓입니다. 그날의 속도나 안내 유무에 따라 운전자 영상 위치가 이동하지 않습니다.

아래 두 그림은 주행 영상과 위치 정보를 사용하지 않은 **가상 예시**입니다. 화면에 표시하는 방식만 바뀌었으며 차량의 감속 계산은 그대로입니다.

### 왼쪽 분기 300m 전

![콤마4 가상 예시. 왼쪽 분기 300m 앞에서 현재 속도 78, 녹색 아크 아래 설정 속도 100, 바로 오른쪽 보라색 Ramp 60과 오른쪽 아래 DM FACE가 보입니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-fork-speed.png)

| 화면에서 찾을 곳 | 그림 읽기 |
|---|---|
| 왼쪽 위 시계 아래 | `<- FORK 300m`은 300m 앞 왼쪽 분기 안내입니다. |
| 큰 흰색 숫자와 초록색 숫자 | 이 예시의 현재 속도는 78km/h, 설정 속도는 100km/h입니다. |
| 초록색 설정 속도 오른쪽 | 보라색 `Ramp`와 `60`은 순정 내비의 연결로 목표 속도 60km/h를 나타냅니다. |
| 오른쪽 아래 | `DM FACE`는 운전자 얼굴을 인식한 상태입니다. 그림은 가상 실루엣입니다. |

### 오른쪽 합류 120m 전

![콤마4 가상 예시. 오른쪽 합류 120m 앞에서 현재 속도 84, 녹색 아크 아래 설정 속도 100, 바로 오른쪽 보라색 Curve 70과 화면 오른쪽 NOO, DM ALERT가 표시됩니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-merge-speed.png)

`MERGE -> 120m`는 오른쪽 합류 안내입니다. 보라색 `Curve` 아래의 `70`은 순정 내비 커브의 목표 속도입니다. 비전이 목표 속도를 정하면 같은 자리에 주황색 `Vturn`이 뜹니다. `DM ALERT`는 운전자 주의 경고입니다. 실제로 큰 경고창이 표시되면 화면 구성이 달라질 수 있습니다.

순정 안내 정보가 오래됐거나 외부 경로가 우선하면 순정 분기 안내가 사라질 수 있습니다. 분기와 합류 안내가 나타나는 조건은 [계기판과 감속 안내](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving)에서 확인하세요.

## LS2 Nav v2 A0 연결 표시

![콤마4 가상 화면 예시. 오른쪽 위에 LS2N A0와 젯슨 온도가 나타나고 첫 지연값을 기다리는 모습](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-ls2-nav-v2.png)

**가상 화면 예시**입니다. 당근웹에서 [LS2 Nav v2 A0](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson)를 선택한 뒤 실제 연결된 모델이 일치하면 오른쪽 위에 **LS2N A0**가 표시됩니다. 설치만 마쳤다면 기존 모델 이름이 보입니다. `Latency -- ms`는 첫 지연값을 기다리는 상태입니다. 온도와 숫자는 설명용입니다.

## Springbok 연결 표시

![콤마4 가상 화면. 오른쪽 위에 Springbok과 젯슨 온도 54°C가 보이고 아래에 지연시간과 콤마 온도, CPU 사용률이 표시됩니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-springbok.png)

**첫 줄의 `Springbok · 54°C`**는 모델 이름과 Jetson 온도입니다. 두 번째 줄은 지연시간이고 세 번째 줄은 콤마4 온도와 CPU 사용률입니다. 그림의 **38.2 ms** 등은 설명용 가상 값입니다. 실제 차량에서 측정한 성능은 아직 확인 전입니다.

당근웹에서는 **Springbok 1.0**으로 선택합니다. 연결 직후에는 첫 지연값이 들어올 때까지 `Latency -- ms`가 보일 수 있습니다. 지연 경고와 T6w5·V8 표시는 이전과 같습니다.

## Scarab과 Springbok을 어떻게 구분하나요?

![콤마4 가상 예시. 왼쪽은 흰색 SCARAB, 오른쪽은 Springbok과 Jetson 온도, 지연시간을 보여 줍니다. 아래의 빨간 SCARAB ERROR는 CD210 복귀 예시입니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-model-choices-springbok.png)

**왼쪽은 콤마4 단독, 오른쪽은 Jetson 연결을 가정한 가상 화면**입니다. 아래 빨간 배지는 별도의 로딩 실패 예시입니다. 각 화면의 숫자는 예시입니다.

| 오른쪽 위 표시 | 의미와 확인 방법 |
|---|---|
| 흰색 `SCARAB` | 내부 모델로 Scarab을 불러왔습니다. 당근웹 **지난 주행 모델**에서도 확인할 수 있습니다. |
| 빨간색 `SCARAB ERROR` | 선택한 Scarab을 불러오지 못해 CD210으로 복귀했습니다. **지난 주행 모델** 옆의 실패 사유를 확인하세요. |
| `Springbok` | 연결된 Jetson 모델의 식별값이 Springbok과 일치합니다. 당근웹에 저장한 이름만으로는 이 표시가 바뀌지 않습니다. |

Jetlink 연결·복구나 외부 GPU 상태가 우선 표시되면 내부 모델 배지가 가려질 수 있습니다. 두 모델 모두 NOO용 지도와 내비 명령을 받지 않습니다. 안내가 보이더라도 모델이 목적지 경로를 따라간다는 뜻은 아닙니다.

[모델 선택, 적용 시점과 복귀 방법](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson)

## 1. T6w5가 연결됐을 때

![콤마4 화면 예시. 오른쪽 위에 JetSON T6w5와 54°C, 아래에 Latency 37.7 ms, COMMA 40°C와 CPU 43%, 흰색 NOO가 보임](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-t6w5.png)

| 표시 | 이렇게 읽으세요 |
|---|---|
| `JetSON T6w5 · 54°C` | 연결된 모델은 N16 KR T6w5입니다. 첫 줄 온도는 Jetson에서 보낸 값입니다. |
| `Latency 37.7 ms` | Jetlink가 보고한 주행 프레임의 실행 시간입니다. 개별 프레임의 값이므로 장시간 평균이나 전체 USB 왕복시간과 다를 수 있습니다. |
| `COMMA 40°C / CPU 43%` | 두 값 모두 **콤마4**의 CPU 정보입니다. 왼쪽이 평균 온도, 오른쪽이 평균 사용률입니다. |
| `SR: 13.8`과 도로명 | 디버그 정보 표시를 켰을 때 나타날 수 있습니다. SR은 조향비입니다. |
| 흰색 `NOO` | 이 예시에서는 연결된 모델이 경로를 기다리고 있습니다. |

## 2. V8이 연결됐을 때

![콤마4 화면 예시. T6w5와 같은 위치에 jetSON N16 v8, 그 아래에 Latency 39.5 ms가 보임](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-v8.png)

**당근웹에서 T6w5를 골랐는데도 `jetSON N16 v8`이 보인다면** 아직 V8이 연결돼 있습니다. 주차 상태에서 당근웹의 **도구 → 모델 변경 → 젯슨 모델**를 엽니다.

1. **Jetlink 호스트에 보낸 선택**에서 요청한 모델을 확인합니다.
2. **Jetlink 호스트 실행 중**에서 연결된 모델을 확인합니다. 재연결 대기 중에는 두 이름이 다를 수 있습니다.
3. 계속 V8이면 [엔진 준비와 복귀 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson)을 확인합니다. T6w5는 Jetson USB 전용이며 콤마4 내부 모델 선택과 별개입니다.

모델명이 표시돼도 준비 상태일 수 있습니다. 실제 주행 프레임이 갱신되는지는 두 번째 줄도 함께 확인하세요. 두 그림의 숫자는 모델 성능을 비교한 측정값이 아닙니다.

## 3. NOO 색상은 무엇이 다를까요?

![NOO 배지 세 가지 예시. 초록색 바탕은 지도 입력 확인, 흰색 테두리는 경로 대기, 주황색 테두리는 지도 입력 확인 필요](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-noo.png)

| 배지 모습 | 의미와 확인할 점 |
|---|---|
| 초록색 바탕 | 최근 유효한 모델용 지도를 확인했습니다. 같은 경로에서 지도 조각만 잠깐 끊기면 마지막 유효 시점부터 최대 2초 동안 초록색이 유지될 수 있습니다. |
| 흰색 테두리 | 안내 경로를 기다립니다. 목적지 설정과 경로 안내 시작 여부를 확인합니다. |
| 주황색 테두리 | 모델용 지도를 확인할 수 없습니다. 안내가 켜져 있다면 위치 수신, 지도 연결, 네트워크 상태를 확인합니다. |
| 배지 없음 | 최근 지도 요청이 없거나 외부 모델의 활성 조건을 충족하지 않은 경우입니다. 먼저 모델 연결과 주행 상태를 확인합니다. |

**초록색 NOO만으로 자동회전이나 감속 여부를 판단할 수 없습니다.** [속도 제어 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving)과 [당근웹의 지도 표시 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map)은 각각 다릅니다.

### 경로를 다시 찾을 때

![콤마4 NOO 배지 가상 예시. 이전 지도를 사용할 때는 초록색, 안내 중에 지도가 철회되면 주황색, 새 모델 지도를 확인하면 다시 초록색입니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-noo-reroute.png)

이전 경로를 철회하면 2초가 지나기 전에도 초록색을 지웁니다. 위 그림은 안내 중 지도 입력을 기다리는 경우입니다. 경로 대기라면 흰색이 되거나 모델 상태에 따라 배지가 사라질 수도 있습니다. 새로운 지도 입력이 확인돼야 다시 초록색으로 바뀝니다.

### 순정 안내 중 NOO를 비교해 보세요

아래는 **콤마4 본체 가상 예시**입니다. 오른쪽 위 JetSON 정보와 오른쪽 아래 운전자 모니터링 영상 사이에 있는 NOO를 확인하세요.

| 안내 중 모델 지도가 유효하지 않은 예 | 모델에 전달할 지도가 확인된 예 |
|---|---|
| ![가상 콤마4 화면. JetSON 정보 아래 NOO가 주황색 테두리로 표시됩니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-approach-wait.png) | ![가상 콤마4 화면. 같은 위치의 NOO가 초록색 바탕으로 표시됩니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-approach-map.png) |

오른쪽처럼 초록색이 되려면 실제로 유효한 모델용 지도가 있어야 합니다. 첫 회전을 멀리서만 수신했다면 차량 위치가 두 번 바뀌는 동안 같은 교차로인지 따로 확인합니다. 위치를 놓치거나 운전자가 페달을 밟으면 이 방식의 입력을 중단합니다. 대기 중에는 안내 상태에 따라 흰 테두리도 보일 수 있습니다.

[당근웹에 화살표만 보이는 경우](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Mapbox) · [첫 회전에서 NOO가 잠깐만 보이는 이유](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson)

## 4. JetSON 패널의 지연 표시

두 그림은 **콤마4 본체 가상 예시**입니다. 오른쪽 위의 두 번째 줄을 보세요. 패널의 주황색은 외부 모델의 응답 지연입니다. NOO 배지나 도로 신호등과는 별개입니다.

| 한 프레임이 50ms를 넘은 예 | 연속으로 50ms를 넘은 예 |
|---|---|
| ![T6w5 주황색 테두리와 Link delay 59.4ms](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-link-delay.png) | ![N16 v8 주황색 테두리와 Link unstable 61.0ms](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-link-unstable.png) |

`Link delay`와 `Link unstable`은 두 모델 모두에서 나타날 수 있습니다. 같은 모델과 연결에서 최근 2초 이내에 확인한 상태만 표시합니다. 이미 연결 오류가 발생한 경우 오류 표시가 우선합니다. 급작스러운 단절은 사전 표시 없이 발생할 수 있습니다. 수동 조작 경고가 뜨면 즉시 직접 운전하고 주차한 뒤 [진단 기록](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Logs)을 확인하세요.

위 두 화면은 가상 예시입니다. 경고 옆의 숫자는 해당 경고를 발생시킨 프레임의 처리 시간입니다. 예를 들어 59.4ms 뒤에 곧바로 37.9ms가 측정돼도 최대 2초 동안 `Link delay · 59.4 ms`가 보입니다. 경고가 끝나면 현재 수치로 돌아갑니다. 경고 프레임의 측정값이 없으면 문구만 표시합니다.

### 숫자가 사라지거나 빨갛게 보이면

| 표시 예시 | 의미 |
|---|---|
| `Latency -- ms` | 해당 모델의 새 프레임을 아직 확인하지 못했거나 측정값이 없습니다. 0ms라는 뜻은 아닙니다. |
| 초록색 `Latency 37.7 ms` | 이번 프레임의 실행 시간이 50ms 이하입니다. |
| 빨간색 `Latency 52.6 ms` 또는 `Latency >50 ms` | 50ms를 넘었으나 최신 지연 상태를 따로 표시할 수 없는 경우입니다. 계속 반복되면 주차 후 연결 상태와 온도를 확인합니다. |
| `jetSON WAIT` · `jetSON RETRY` | 호스트와 연결 중이거나 재연결을 시도하고 있습니다. |
| `jetSON DATA?` | 연결 준비 후 상태 정보가 오래됐거나 최신 상태를 확인하지 못했습니다. |
| `jetSON HOT` · `jetSON ERROR` | 호스트가 경고 또는 오류를 보고했습니다. 주차 후 당근웹의 Jetson 상태와 [진단 로그](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Logs)를 확인합니다. |

온도와 사용률은 반올림한 숫자가 다음 기준을 넘으면 빨간색으로 바뀝니다. 각 장치의 보호 동작이나 정지 기준과는 별개입니다.

| 화면 위치 | 빨간색으로 바뀌는 표시값 |
|---|---|
| 첫 줄의 Jetson 온도 | 70°C 초과 |
| 세 번째 줄의 콤마 CPU 온도 | 65°C 초과 |
| 세 번째 줄의 콤마 CPU 사용률 | 80% 초과 |

## 5. 주행 중에는 본체 업데이트 버튼이 어떻게 보이나요?

![콤마4 기기 설정 예시. 주행 중에는 update openpilot 문구가 흐리고 주행 종료 후 대기 상태에서는 밝음](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-update.png)

왼쪽과 오른쪽은 같은 버튼의 서로 다른 상태입니다. 콤마4가 주행 상태인 동안은 본체에서 새 버전을 확인하거나 다운로드하거나 업데이트를 위해 재부팅할 수 없습니다. 주차 후에는 [당근웹 Git Pull 절차와 예상 시간](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates)을 참고하세요.

## 6. 지도 패널의 대기 문구

![대형 지도 패널 가상 예시. 차례로 Recalculating route, Waiting for route, Waiting for position이 보입니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/nav-panel-reroute.png)

대형 지도 패널을 지원하는 화면의 가상 예시입니다. 콤마4 기본 화면은 위의 NOO 배지를 확인하세요. 지도 설정이 준비된 상태에서 `Recalculating route`는 경로 재탐색, `Waiting for route`는 새 경로 선택 대기, `Waiting for position`은 위치 대기를 뜻합니다. 재계산 중에 이전 위치와 회전선이 사라져도 재탐색 문구를 먼저 표시합니다.

![대형 순정 내비 지도 패널 가상 예시. 회전 때 지도가 차량 방향을 따라가고, LAST FIX에서 마지막 방향을 유지한 뒤 신호가 돌아오면 부드럽게 방향을 맞춥니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/stock-map-imu.png)

순정 위치가 정상일 때 대형 패널은 콤마의 IMU 회전 정보를 화면 방향에만 반영합니다. `LAST FIX`에서는 마지막 방향을 유지하고, 위치 신호가 돌아오면 순정 방위로 서서히 맞춥니다. 적용 범위는 대형 순정 내비 지도 패널입니다.

## 7. 당근비전과 미니 HUD의 감속 이유

![당근비전 가상 예시. 비전 커브 VTURN 45, 좌우회전 TURN 30, 내비 커브 CURVE 50, 연결로 RAMP 40이 오른쪽 위에 표시됩니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/vision-speed-reasons.png)

속도 패널 오른쪽 위에는 현재 목표속도를 결정한 이유 하나가 표시됩니다. 좌회전 안내 중에도 비전 커브가 목표속도를 정하면 `VTURN`이 표시됩니다. 그림 속 숫자는 배포 버전의 표시 코드에 가상 속도를 넣어 만든 예시입니다. 실제 목표속도는 주행 상황과 설정에 따라 달라집니다.

| 문구 | 감속 이유 |
|---|---|
| `VTURN` | 전방 비전으로 계산한 커브 속도 |
| `TURN` | 좌회전 또는 우회전 |
| `CURVE` | 순정 내비 또는 외부 경로의 커브 |
| `RAMP` | 순정 연결로 |
| `FORK` · `UTURN` | 분기 · 유턴. 외부 내비가 램프와 분기를 같은 값으로 보낼 때는 `FORK`로 표시할 수 있습니다. |
| `ATC` · `ATC2` · `MODEL` | 종류가 불분명한 자동 회전 제어 · 다음 지점 감속 · 모델 감속 |

회전이나 커브 감속이 끝나면 이전 이유를 지웁니다. 다른 데이터만 계속 들어올 때는 1초가 지난 회전 정보를 지웁니다. 리플레이는 재생 중인 기록의 시각을 사용합니다. 설정과 감속 계산 방식은 그대로입니다.

<a id="설정한-차간거리의-흰-선"></a>

### 당근비전의 동적 추종거리

![당근비전 가상 예시 네 장면. 목표가 30m에서 14m로 바뀌면 0.4초 뒤 흰 선은 약 24m, 2초 뒤 약 14m에 보입니다. 주차 후 P단에서는 선과 차량 상자를 숨깁니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/vision-gap-line.png)

**가상 예시**입니다. 60km/h에서 목표가 30m에서 14m로 바뀐 상황을 초당 20회 계산했습니다. 0.4초 뒤에도 화면에는 `24 m`가 보입니다. 숫자와 선 모두 표시용 필터를 거치므로 목표가 급변하면 한동안 차이가 납니다.

**화면 표시 → 정보 표시 → 패스끝표시**(`ShowPathEnd`, 기본 1·켜짐)에서 흰 선과 숫자를 켜거나 끕니다. 이 설정은 주행 제어에 영향을 주지 않습니다. [거리 계산 방법](#선의-위치)

## 8. TURN, RAMP, MERGE는 어디에 표시될까요?

[**당근웹 Mapbox 예시 11장 보기**](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Mapbox)에서 실제 표시 문구와 회색 경로선의 변화를 나란히 확인할 수 있습니다.

콤마4 속도 패널의 `FORK`·`MERGE`는 순정 안내 신호를 읽습니다. **당근웹 → 주행 화면 → 영역 2 → Mapbox** 또는 **내비게이션** 페이지에서는 실제 도로 연결과 차량 위치도 함께 확인합니다. 두 곳의 문구와 표시 시점은 서로 다를 수 있습니다.

| 당근웹 지도 예시 | 의미 |
|---|---|
| `WAITING FOR ROUTE` | 새 순정 경로 선택을 기다립니다. |
| `CHECKING ROUTE` | 어느 길로 이어지는지 확인하고 있습니다. |
| `AHEAD 1.1 KM` | 먼저 받은 먼 안내까지의 거리입니다. |
| `TURN > 170 M` | 지도에서 우회전할 길이 확인됐습니다. 왼쪽이면 `<`가 표시됩니다. |
| `EXIT > 300 M` → `RAMP` → `MERGE 120 M` | 오른쪽 진출로, 연결로 주행, 본선 합류 안내의 예시입니다. 각 단계의 근거가 부족하면 해당 문구가 생략됩니다. |
| `LAST FIX` | 마지막으로 위치를 확인한 지점 주변 배경만 잠시 유지합니다. |

[지도 표시와 GPS 대기 자세히 보기](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) · [모델 표시 코드](https://github.com/TUNAISGOD/openpilot/blob/TUNA-RUST/rust/crates/ui-application/src/onroad/hud/jetson.rs) · [NOO 색상](https://github.com/TUNAISGOD/openpilot/blob/TUNA-RUST/rust/crates/ui-application/src/onroad/hud/noo.rs) · [지도 입력 판정](https://github.com/TUNAISGOD/openpilot/blob/TUNA-RUST/rust/crates/mapsd/src/noo.rs)
