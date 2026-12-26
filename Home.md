# TUNA-RUST 한국어 사용 안내

**[TUNA-RUST 기능별 안내](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST)** · **[한국어 설정 사전](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Settings)** · [공개 브랜치 열기](https://github.com/TUNAISGOD/openpilot/tree/TUNA-RUST)

TUNA-RUST는 투싼 NX4의 순정 내비·계기판과 콤마4, Jetson을 연동한 개인 배포 브랜치입니다. 처음 설치된 브랜치가 다르면 먼저 수동 업데이트 안내에서 최초 연결 절차를 확인하세요.

## 콤마4 화면을 처음 보시나요?

[![콤마4 가상 예시. 왼쪽 분기 300m 앞에서 녹색 아크 아래에 설정 속도 100이 있고 바로 오른쪽에 보라색 Ramp와 목표 속도 60이 보입니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-fork-speed.png)](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display)

[**콤마4 예시 화면 전체 보기**](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display) · [젯슨 모델 전환](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson) · [당근웹 지도 표시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map)

위 그림은 가상 배경과 예시 수치로 구성했습니다. 오른쪽 위 첫 줄은 Jetson, 세 번째 줄은 콤마4의 상태입니다. 오른쪽 아래에는 운전자 모니터링(DM) 영상과 상태 문구가 표시됩니다. 초록색 `100`은 설정 속도이고, 바로 오른쪽의 [보라색 `Ramp`와 숫자 `60`](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#콤마4-기본-화면에서-감속-확인)은 순정 내비의 램프 목표 속도입니다.

[**현재 속도 아래의 주행 모드 비교**](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#현재-속도-아래의-주행-모드) · 왼쪽의 기존 화면과 오른쪽의 새 화면을 비교해 보세요.

[![가상 예시 · 실제 주행 화면 아님. 콤마4의 속도 88과 CRUISE 아래에 빨간 고속 배지가 추가된 전후 비교와 녹색 연비, 주황색 안전, 흰색 일반, 빨간색 고속 예시](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-driving-mode-before-after.png)](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#현재-속도-아래의-주행-모드)

## 당근웹의 Mapbox 화면이 궁금하신가요?

[![가상 교차로에서 도로를 확인할 때는 CHECKING ROUTE가 보이고, 확인된 뒤에는 TURN과 우회전 방향이 보입니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/mapbox-turn.png)](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Mapbox)

[**Mapbox 그림 11장으로 보는 회전·진출·합류·지하주차장**](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Mapbox) · [순정 내비 연동 설정](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map)

가상 도로 예시입니다. 순정 안내는 양쪽 모두 우회전입니다. 왼쪽은 어느 길로 꺾는지 확인 중이고, 오른쪽은 지도와 연결된 상태입니다.

## 무엇을 확인하고 싶으신가요?

| 궁금한 내용 | 설명 |
|---|---|
| 차에서 원할 때만 업데이트하려면? | [처음 한 번 연결하고 이후에는 당근웹에서 받기](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates) |
| NOO가 주황색이거나 지연시간이 `-- ms`로 보이면? | [콤마4 상태별 화면과 확인 순서](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display) |
| 지하에서 지도가 사라지거나 램프를 지나고 있다면? | [차량 GPS, 마지막 위치, RAMP와 MERGE](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) |
| `WAITING FOR ROUTE`와 `CHECKING ROUTE`는 어떻게 다른가요? | [새 경로 대기와 교차로 확인](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Mapbox) |
| 깜빡이를 켰더니 `blinker seen`이나 `car in blindspot`이 떠요 | [표시 조건과 가상 예시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#깜빡이와-사각지대-안내) |
| 순정 안내와 지도 방향이 같은데 왜 감속하지 않았을까? | [분기 감속 조건, CCNC 계기판과 차로변경](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving) |
| LS2, Scarab과 Springbok은 어디서 선택하나요? | [내부 모델과 Jetson 모델 선택](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson) · [실행 상태 확인](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display) |
| 속도 아래에 색이 있는 글자가 떠요 | [주행 모드 네 가지와 배지가 사라지는 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#현재-속도-아래의-주행-모드) |
| 아이폰 핫스팟에서 지도가 늦거나 전송이 멈춰요 | [지도와 안내](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map#지도와-안내가-따로-보일-때) · [로그 전송](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Logs#아이폰-핫스팟에서-로그-전송) |
| 속도 위의 Carrot이 회색이거나 초록색이에요 | [Carrot 색상의 의미](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#parallax-자동-전환) · [모드 3 설정과 LFA 조작](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson#당근크루즈모드와-lfa) |
| T6w5를 선택했는데 왜 V8이 보일까? | [Jetson USB 연결, 실제 실행 모델과 NOO 색상](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson) |
| 주행을 다시 확인하려면? | [시간대로 영상·로그 받기와 감속 원인 대조](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Logs) |
| 앞차가 없는데 길 위에 흰 선이 보여요 | [동적 추종거리와 앞차가 없을 때의 기준 거리](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#차간거리-기준선과-p단-화면) |
| 설정 이름이나 메뉴 위치를 찾으려면? | [이 브랜치의 메뉴 274개를 한국어로 검색하기](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Settings) |

## 최근 변경

**12월 26일 · 콤마4 주행 모드와 지도·로그 전송**

- 현재 속도 아래에서 [연비·안전·일반·고속의 색과 글자](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#현재-속도-아래의-주행-모드)를 확인하세요. `CRUISE`나 홀드가 떠도 유효한 주행 모드는 따로 표시합니다.
- 일반 Wi-Fi에서는 직접 연결합니다. 등록된 아이폰 핫스팟에서 프록시 앱이 응답하면 [지도 타일과 길찾기](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map#지도와-안내가-따로-보일-때), [로그 전송과 WebDAV](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Logs#아이폰-핫스팟에서-로그-전송)에도 해당 연결을 사용합니다. 지도와 내비 안내는 각각 확인하세요.
- [직전 설치본 `1f5eeef89`](https://github.com/TUNAISGOD/openpilot/commit/1f5eeef899a84378ef7d3ba2dba741a766f15747)에서는 XZ 35개, 81,709,324바이트를 받습니다. 젯슨 배포 8은 유지합니다. [수동 Git Pull과 예상 시간](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates#평소-업데이트)

[설치본 `dfb69066b`](https://github.com/TUNAISGOD/openpilot/commit/dfb69066b5b18a3cd5a111849a827ff62c388ab6) · [한국어 릴리스 노트](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-68fde29149abbcb3bbad650fe902e96283ad962e) · [빌드 소스 `68fde2914`](https://github.com/TUNAISGOD/openpilot/commit/68fde29149abbcb3bbad650fe902e96283ad962e) · [직전 배포와 비교](https://github.com/TUNAISGOD/openpilot/compare/1f5eeef899a84378ef7d3ba2dba741a766f15747...dfb69066b5b18a3cd5a111849a827ff62c388ab6)

### 직전 두 배포

- [12월 26일 · 급커브 목표속도와 우회전 포켓 인식](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-4327b0b0e110f554b13383fbbba9183751768e1a)에서 주행 보조 조건을 조정했습니다. 이번 배포는 그 조건을 유지합니다.
- [12월 25일 · 아이폰 핫스팟을 통한 Git과 패키지 다운로드](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-e62994fe488af9e16e8a0930d5034ac6c1d48258)를 적용하고 재부팅한 버전부터 수동 업데이트에도 프록시를 쓸 수 있습니다.

### 12월 25일의 앞선 변경

**12월 25일 · 동적 추종거리 표시와 투싼 램프 감속 조건 개선**

- **흰 선과 순정 링**은 앞차를 추적할 때 종방향 목표거리를 부드럽게 따라갑니다. 앞차가 없거나 목표거리가 0 이하면 설정 기준 거리로 돌아옵니다. 표시가 늦을 수 있어 제동 판단에 쓰면 안 됩니다. [끼어들기 가상 예시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#차간거리-기준선과-p단-화면)
- **본선에서 출구를 지날 때**는 출구 쪽 지시등이나 같은 경로에서 12초 이내의 기록이 있어야 순정 램프 감속 후보를 선택합니다. 경로를 다시 찾으면 기록을 지웁니다. 지시등 없이 진출하면 사전 감속이 늦어질 수 있습니다. [적용 조건과 기본값](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving#본선과-진출-램프의-감속-조건)
- [직전 설치본 `098524bad`](https://github.com/TUNAISGOD/openpilot/commit/098524bad1c822c4bc4c4c80617a55f22834a542)에서는 XZ 8개, 29,904,932바이트(28.52 MiB)를 받습니다. 젯슨 배포 8은 그대로입니다. [주차 후 Git Pull과 예상 시간](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates#평소-업데이트) · 실기 설치, 표시와 주행은 미검증입니다.

### 이전 배포에서 바뀐 내용

**12월 24일 · 차간거리 기준선, P단 차량 숨김과 차로 중앙 보정 스위치**

- [12월 24일 설치본](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-6b0736467ff486baabe07650d2d6de08d2493ef3)에서 도입한 설정 기준선은 이제 앞차가 없거나 목표거리가 유효하지 않을 때 사용합니다. [가상 예시와 계산 방법](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#차간거리-기준선과-p단-화면)
- P단에서는 앞차와 주변 차량 표시, 차간거리 선을 숨깁니다. D·N·R단에서는 이전처럼 차량을 표시합니다.
- 고속도로에서 Parallax가 차로 중앙으로 보정하는 기능을 끄고 켤 수 있습니다. 당근크루즈모드 2·3의 조향은 운전자가 핸들을 조작하거나 차로를 바꿀 때 기본 조향에 양보합니다. [작동 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson#고속-차로-중앙-보정)
**12월 24일 · 젯슨 배포 8과 아이폰 핫스팟 다운로드**

- [서명 배포 8](https://github.com/TUNAISGOD/openpilot/releases/tag/nx4-jetson-8)은 r2가 늦어진 원인을 더 자세히 기록합니다. 모델과 주행 동작은 배포 7과 같습니다.
- 등록된 아이폰 핫스팟의 프록시로 젯슨 파일을 받을 수 있습니다. 일반 Wi-Fi에서는 지금처럼 바로 받습니다. [당시 릴리스 노트](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-2f2b7a98b10a3ef1fb9e4549c03aa6c7174797e5)

**12월 24일 · 콤마4 Vturn 유지 표시와 cam 색상 구분**

- 비전 커브의 목표 속도가 설정 속도보다 낮으면 콤마4에 `Vturn`이 계속 보입니다. 지금까지는 Parallax 개입, 앞차 추종, 속도 유지 중에 사라졌습니다.
- 제한 사유는 초록색 설정 속도 바로 오른쪽에 나옵니다. 순정 내비 카메라 문구는 `HDA cam`에서 `cam`으로 바뀌었고, 순정은 보라색, 외부 내비는 주황색입니다. [여덟 가지 가상 예시와 표시 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#콤마4-기본-화면에서-감속-확인)
- 콤마4 기본 화면만 바뀌었습니다. 감속 제어와 젯슨은 그대로이며 실기 확인 전입니다. [수동 업데이트와 예상 시간](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates#평소-업데이트) [당시 릴리스 노트](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-1f186a7b175d2cd9f829bcffc23cf2362a26ac4d)

**12월 24일 · Parallax V4.2.14와 인터넷 없이 하는 젯슨 업데이트**

- 젯슨의 Parallax와 Springbock NOO v8 r2가 V4.2.14 가중치를 씁니다. 단독 모델은 콤마4에 [`PX 4.2.14`](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#연결된-모델-확인)로 표시되고, r2는 `SB NOO r2`라는 이름을 그대로 씁니다. [가속 제안](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson#가속-제안-비교)은 V4.2.12보다 평균 0.43m/s² 강합니다. 당근크루즈모드 0에서는 이 제안을 쓰지 않습니다.
- **원본에 새 주의 사항이 추가됐습니다.** 스스로 차로를 바꾸거나 회전할 수 있고, 잘못된 차로에서 진출하려 할 수 있습니다. 고속도로 차로 안 흔들림과 보행자 앞에서 멈추지 않는 문제도 남아 있습니다.
- 콤마4와 젯슨을 함께 업데이트한 뒤 주차 중에 [모델을 다시 골라야](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson#nx4-ccnc와-grid8-모델-선택) 합니다. 젯슨에 설치하면 V4.2.12가 삭제되며 배포 6으로 되돌릴 수 없습니다. [업데이트 조건과 예상 시간](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates#평소-업데이트)
- PC에서 콤마4에 미리 저장한 젯슨 파일을 [인터넷 없이 설치](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates#인터넷-없이-젯슨-설치하기)할 수 있습니다. 투싼 NX4 실기 확인 전입니다. [당시 릴리스 노트](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-848658b4173d25340bfe24f2ec586d656162659e)

**12월 23일 · Git Pull과 젯슨 연결 개선**

- 콤마4에 옛 기록이 남아 Git Pull이 반복해서 실패하던 문제를 고쳤습니다. 젯슨은 모델을 LS2로 바꾸지 않아도, 시동을 끈 상태에서도 설치할 수 있습니다. [당시 릴리스 노트](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-bb23014e2d7a9a254b20736c067af7362e9648e1)
- 주행 중 젯슨 모델로 합류하는 데 필요한 시간을 5초에서 2초로 줄이고, r2가 밀리면 보조 영상 전송을 잠시 쉽니다. [당시 릴리스 노트](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-47d0da786252aef7eabf21d579fbb9152177a593)
- 같은 방향으로 레버를 고정해도 진행 중인 내비 회전을 유지합니다. 고정 레버로 회전을 판단하는 시험 기능(`LeverTurnIntent`)은 기본으로 꺼져 있습니다. [당시 릴리스 노트](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-71c5954e7dd39c6e3b6dd0d166759c59ceae217c)

**12월 23일 · Parallax V4.2.12와 좌회전하는 앞차**에서 `SignalAssistMode`가 1 또는 2이면 직진·좌회전 겸용 차로에서 좌회전하는 앞차를 따라가려는 조향을 최대 3초 동안 줄입니다. 기본값 0에서는 달라지지 않습니다. **좌회전하려면 깜빡이를 켜세요.** 모델은 V4.2.14 배포가 대체했습니다. [당시 릴리스 노트](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-d3c4a7faef58cc33dcdf9987ae48e8c8700702d0)

**12월 23일 · Parallax V4.2.11, 가속 페달과 정차 보조**에서 젯슨 두 모델의 가중치를 바꿨습니다. 가속 페달로 감속을 넘겨도 뒤따르는 카메라·구간·커브 감속은 유지됩니다. 정차 보정을 켠 경우 앞차 뒤에서 마지막 제동이 부드러워지고 조금 더 가까이 설 수 있습니다. 모델은 이후 배포가 대체했습니다. [당시 릴리스 노트](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-852ba50438e22064c6d3d64da452163267f5deec)

**12월 23일 · 당근웹 Git Pull 창**에서 시작 상태와 젯슨 설치가 보류된 이유를 보여 줍니다. 젯슨 USB가 아직 준비되지 않았으면 파일부터 받아 둡니다. [화면에 나오는 안내](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates#평소-업데이트)

**12월 23일 · Parallax V4.2.9**로 젯슨 두 모델의 가중치를 바꿨습니다. 이후 V4.2.11과 V4.2.12가 이 버전을 대체했습니다. [당시 릴리스 노트](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-f00c7f5d4b0ea99ccf6c17fc6d2b4cfa48a8b8e4)

**12월 23일 · 비전 커브 감속과 깜빡이 안내**

- 전방 비전이 커브를 보고 속도를 줄이기 시작하는 시점을 앞당겼습니다. 커브에 들어선 뒤에는 횡가속도가 정해진 한도 안이면 추가 감속을 줄입니다. [작동 조건과 한계](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving#전방-비전-커브-감속)
- Parallax가 조향하는 동안 한쪽 깜빡이를 켜면 콤마4에 [`Blinker seen`](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#깜빡이와-사각지대-안내)이 뜹니다. 30km/h 이상에서 그쪽 사각지대에 차가 감지되면 `Car in Blindspot`으로 바뀝니다. **차로 변경 승인이나 옆 차로가 비었다는 뜻이 아닙니다.**

두 변경 모두 투싼 NX4 실차 확인 전입니다. [수동 업데이트](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates#평소-업데이트)

**12월 22일 · 콤마4 감속 표시**에서 앞차를 따라 속도를 줄일 때 뜨던 주황색 문구를 없앴습니다. 확인된 감속 사유와 목표 속도를 `Ramp`와 `60`처럼 두 줄로 보여 줍니다. [순정 내비·외부 내비·비전의 색과 숫자 비교](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#콤마4-기본-화면에서-감속-확인)을 가상 예시로 확인하세요. 표시 조건과 위치는 12월 24일 배포에서 바뀌었습니다. 콤마4 기본 화면에만 적용되며 실기 확인 전입니다.

**12월 22일 · Springbock NOO v8 r2**를 주차 중 직접 선택하면 콤마4에서 [`SB NOO r2` 배지](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#연결된-모델-확인)를 확인할 수 있습니다. [수동 Git Pull](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates#평소-업데이트)로 젯슨 설치가 끝나면 구형 NOO v8이 제거됩니다. 이전에 구형을 골랐다면 LS2로 돌아가며, r2는 자동으로 켜지지 않습니다. 실기 검증 전 실험 모델입니다.

CCNC 계기판 순정형 표시를 켠 차량에서는 좌우 차선 위치가 반복해서 튀는 현상을 줄였습니다. [적용 조건과 한계](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving#ccnc-계기판과-hud)를 확인하세요.

[콤마4 감속 표시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#콤마4-기본-화면에서-감속-확인)에서 램프·회전·비전 등 설정 속도보다 낮은 제한이 걸린 이유를 확인할 수 있습니다. [대형 순정 지도 패널](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#6-지도-패널의-대기-문구)은 회전 중 방향 추적과 위치 신호가 돌아올 때의 전환을 개선했습니다.

모드 3은 부팅할 때 꺼져 있습니다. LFA버튼작동모드를 2로 설정하고 LFA를 짧게 눌렀다 떼면 **회색 Carrot**이 뜹니다. 일반 크루즈는 따로 켜세요. [초록색으로 바뀌는 조건과 화면 예시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#parallax-자동-전환) · [고속 차로 중앙 보정 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson#고속-차로-중앙-보정)

[설치 기준 `dfb69066b`](https://github.com/TUNAISGOD/openpilot/commit/dfb69066b5b18a3cd5a111849a827ff62c388ab6) · [한국어 릴리스 노트와 콤마4 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-68fde29149abbcb3bbad650fe902e96283ad962e) · [젯슨 서명 배포 8](https://github.com/TUNAISGOD/openpilot/releases/tag/nx4-jetson-8) · [순정 내비 ATC 설정](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving#순정-내비-감속이-작동하는-조건) · [젯슨 모델의 NOO 진단](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson#noo-진단-읽기)

순정 진출 방향 지점과 분기 구간의 거리가 30m 넘게 다르면 해당 진출을 모델 경로로 쓰지 않습니다. [Mapbox 가상 예시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Mapbox#길을-잘못-들거나-경로가-만료된-경우)에서 안내 만료 후 접근선이 사라졌다가 다시 보이는 조건을 확인하세요.

[젯슨 모델 선택과 복귀](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson#nx4-ccnc와-grid8-모델-선택)에서 Parallax V4.2.14와 r2의 차이를 확인하세요. 당근크루즈모드 기본값은 0입니다.

[이전 배포판 `1d32817c`](https://github.com/TUNAISGOD/openpilot/commit/1d32817ca183e9b3c9e42d8398b9ee08f006bf08) · [한국어 릴리스 노트와 콤마4 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-1e5e7c05d7ba5ee188bd7c0c7b258ab3de0639d8) · [빌드 소스 `1e5e7c05`](https://github.com/TUNAISGOD/openpilot/commit/1e5e7c05d7ba5ee188bd7c0c7b258ab3de0639d8) · [당근웹 수동 Git Pull](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates)

### 이전 배포 내용

[배포판 `329053de`](https://github.com/TUNAISGOD/openpilot/commit/329053dea2fb11b77d39ff3472dc06fcaf5de29f) · [한국어 릴리스 노트와 콤마4 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-93544b2654aa4f1bd42b37f1a3f9425c35da15d5) · [빌드 소스 `93544b26`](https://github.com/TUNAISGOD/openpilot/commit/93544b2654aa4f1bd42b37f1a3f9425c35da15d5) · [당근웹 수동 Git Pull](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates)

2026년 12월 20일 [배포판 `a28425f7`](https://github.com/TUNAISGOD/openpilot/commit/a28425f7bcc9ff9a2adb34466a751eb7ae329364) · [한국어 릴리스 노트와 콤마4 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-48d903aaa98b7f1890e5f4655dec07e72d016b11) · [빌드 소스 `48d903aa`](https://github.com/TUNAISGOD/openpilot/commit/48d903aaa98b7f1890e5f4655dec07e72d016b11) · [당근웹 수동 Git Pull](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates)

CCNC 차선 표시나 차선 변경 차단을 켜면 콤마4의 [VISION 카드](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#vision-카드)가 표시용 인식 결과를 기준으로 상태를 보여 줍니다. **작동(ON)** 중에도 확인되지 않은 차선은 `?`로 보입니다. 작동 표시는 차선 변경 허가를 뜻하지 않습니다. **실기 미검증**입니다.

**2026년 12월 17일 · [배포판 `057a0d1d`](https://github.com/TUNAISGOD/openpilot/commit/057a0d1de8b90d27b25275711da503a700542208)**

당근웹 **Git Pull** 후 호환되는 Jetson Orin과 주차 중 USB로 연결하면 [LS2 Nav v2 A0](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson) 엔진을 자동으로 준비합니다. 기존 모델 선택은 유지됩니다. LS2를 쓰려면 준비가 끝난 뒤 당근웹에서 직접 선택하세요.

[![콤마4 가상 화면 예시. 오른쪽 위에 LS2N A0와 젯슨 온도가 나타나고 첫 지연값을 기다리는 모습](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-ls2-nav-v2.png)](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display)

[![콤마4 가상 예시. 경고 프레임의 지연 59.4ms를 보여 줍니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-link-delay.png)](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display)

[![콤마4 가상 예시. 왼쪽은 흰색 SCARAB, 오른쪽은 Springbok과 Jetson 온도, 지연시간을 보여 줍니다. 아래의 빨간 SCARAB ERROR는 CD210 복귀 예시입니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-model-choices-springbok.png)](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display)

Scarab 실행 파일은 업데이트에 포함됩니다. Springbok은 Jetson에 전용 엔진을 따로 준비해야 합니다. Scarab과 Springbok은 NOO를 지원하지 않으며 실차 검증 전입니다.

[장치별 모델 선택 방법](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson) · [한국어 릴리스 노트와 콤마4 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-dbfdda5320ce91bd94d81266be352001c0f675be) · [수동 업데이트](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates)

### 앞선 내비 표시 개선

**2026년 12월 16일 · [배포판 `81e42e47`](https://github.com/TUNAISGOD/openpilot/commit/81e42e47fbe5a2604a3e5a7bb685bb5f11a36496)**에서 경로가 바뀌면 이전 회전과 초록색 NOO를 지우고 새 안내를 확인합니다. 당근비전의 감속 이유도 비전 커브 `VTURN`, 좌우회전 `TURN`, 내비 커브 `CURVE`, 연결로 `RAMP`로 구분합니다.

[한국어 릴리스 노트와 콤마4 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-3e0d086491257f7bf8b15620f55f6e75be548b95) · [당근웹 수동 업데이트](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates) · [NOO가 다시 켜지는 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display)

[![가상 지도 예시. 왼쪽은 WAITING FOR ROUTE가 뜬 새 경로 대기 상태이고 오른쪽은 CHECKING ROUTE가 뜬 도로 확인 상태입니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/mapbox-reroute.png)](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Mapbox)

### 이전 배포

**2026년 12월 15일 · [배포판 `888d17ac`](https://github.com/TUNAISGOD/openpilot/commit/888d17ac35d743bde59368a245d5531b0ecdbb47)**에서는 다음 회전 안내를 기다리는 중에도 진행 방향이 확인되면 당근웹 지도가 차가 가는 쪽을 위로 보여 줍니다. 멀리서 미리 받은 첫 회전도 교차로 근처에서 다시 확인합니다.

[![같은 도로의 가상 예시. 왼쪽은 북쪽이 위인 위치 점, 오른쪽은 차가 진행하는 방향이 위인 화살표입니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/mapbox-heading.png)](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Mapbox)

[지도에서 회전 방향을 표시하는 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) · [콤마4의 초록색 NOO와 주황색 테두리](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display) · [모델 지도 확인 기록](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Logs)

연결 상태가 불안정할 때는 아래와 같이 표시됩니다.

[![Link unstable과 61.0ms가 보이는 콤마4 가상 화면](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-link-unstable.png)](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display)

[Jetlink 지연 읽기](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display) · [45초가 지나면 바뀌는 지도](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Mapbox) · [주차 후 수동 업데이트](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates) · [콤마4 실행 파일 묶음](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-947247c4a31df837115bcd9f009ca602b14a3f92)

**처음 전환할 때** 재부팅 중에도 인터넷을 연결해 두세요. 콤마4는 PC에서 미리 빌드한 실행 파일을 설치합니다. 기존 자산을 재사용하면 첫 전환은 당근웹 Git Pull부터 정상 화면까지 약 3~8분으로 예상합니다.

### 이전 버전

[2026년 12월 15일 · `97b63e3d`](https://github.com/TUNAISGOD/openpilot/commit/97b63e3de9da4896b5a83f9a925543350a0c7923)에는 지도 재연결·빈 타일 복구, 물음표 안내 진단, 분기·합류와 속도 표시, 콤마4 본체 업데이트 제한, 차로변경 음성과 화면 렌더링 진단이 포함됩니다. [기능별 안내](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST)과 [주차 후 수동 Git Pull 방법과 예상 시간](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates)을 확인하세요.

[앞선 배포분](https://github.com/TUNAISGOD/openpilot/commit/1823b5d009d62c319ef90ebfa299c9436daf1fce)의 수동 Git Pull, 차량 위치를 활용한 지도 표시, 회전 후 최대 500m 연장과 램프 안내, 자동 로그 업로드 중단도 유지합니다.

[TUNA-RUST 변경 이력](https://github.com/TUNAISGOD/openpilot/commits/TUNA-RUST)에서 배포된 커밋을 확인할 수 있습니다. 이전 버전의 설명은 그 커밋의 `docs/TUNA-RUST` 폴더에서 확인하세요.

기존 [공통 설정 목록](https://github.com/TUNAISGOD/openpilot/wiki/Settings-Catalog)에는 다른 버전의 설정도 있습니다. TUNA-RUST의 메뉴 이름과 지원 범위는 이 브랜치의 한국어 사전을 기준으로 확인하세요.
