# TUNA-RUST 기능별 위키

<!-- tuna-source dfb69066b5b18a3cd5a111849a827ff62c388ab6 -->

[**콤마4 화면 예시와 NOO 색상**](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display) · [**Mapbox 상황별 그림 11장**](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Mapbox) · [지도 설정](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) · [**주차 후 수동 Git Pull**](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates)

[공개 브랜치](https://github.com/TUNAISGOD/openpilot/tree/TUNA-RUST) · [변경 이력](https://github.com/TUNAISGOD/openpilot/commits/TUNA-RUST) · [업데이트 방법](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates) · [한국어 설정 사전 274개](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Settings)

모드 3은 부팅할 때 꺼져 있습니다. LFA버튼작동모드를 2로 설정하고 LFA를 짧게 눌렀다 떼면 **회색 Carrot**이 뜹니다. 일반 크루즈는 따로 켜세요. [초록색으로 바뀌는 조건과 화면 예시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#parallax-자동-전환) · [고속 차로 중앙 보정 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson#고속-차로-중앙-보정)

[설치 기준 `dfb69066b`](https://github.com/TUNAISGOD/openpilot/commit/dfb69066b5b18a3cd5a111849a827ff62c388ab6) · [한국어 릴리스 노트와 콤마4 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-68fde29149abbcb3bbad650fe902e96283ad962e) · [젯슨 서명 배포 8](https://github.com/TUNAISGOD/openpilot/releases/tag/nx4-jetson-8) · [순정 내비 ATC 설정](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving#순정-내비-감속이-작동하는-조건) · [젯슨 모델의 NOO 진단](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson#noo-진단-읽기)

순정 진출 방향 지점과 분기 구간의 거리가 30m 넘게 다르면 해당 진출을 모델 경로로 쓰지 않습니다. [Mapbox 가상 예시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Mapbox#길을-잘못-들거나-경로가-만료된-경우)에서 안내 만료 후 접근선이 사라졌다가 다시 보이는 조건을 확인하세요.

투싼 NX4 HEV PE, 콤마4, USB로 연결한 Jetson Orin Nano Super 조합을 중심으로 정리한 개인 배포판입니다. 다른 차량에서는 순정 내비 신호, 계기판 옵션과 사용할 수 있는 기능이 다릅니다. 이 브랜치의 기능은 운전자 보조용입니다. 화면 표시를 근거로 차량이 스스로 회전하거나 감속할 것으로 판단하지 마세요.

## 이번 버전의 변경점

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

[빌드 소스 `8f7e21f64`](https://github.com/TUNAISGOD/openpilot/commit/8f7e21f642436e900ac9190b8a539bf4a05efd3c) · [배포 내용과 검증 결과](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-8f7e21f642436e900ac9190b8a539bf4a05efd3c) · [직전 배포와 비교](https://github.com/TUNAISGOD/openpilot/compare/098524bad1c822c4bc4c4c80617a55f22834a542...38187677a36992c5fd4d6a6074625d0b15e32e27)

### 앞선 배포에서 바뀐 내용

**12월 24일 · 차간거리 기준선, P단 차량 숨김과 차로 중앙 보정 스위치**

- **차간거리 기준선**을 도입했습니다. 12월 25일부터는 앞차가 없거나 목표거리가 유효하지 않을 때 이 기준을 사용합니다. [가상 예시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#차간거리-기준선과-p단-화면)
- **P단** · 앞차와 주변 차량, 차간거리 선을 숨깁니다. 콤마4 기본 화면에서는 앞차 테두리와 주변 차량의 속도 숫자가 사라집니다.
- **순정 계기판** · [`CCNC 계기판 순정형 표시`](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving#ccnc-계기판과-hud)를 켠 경우에만 앞차 없이도 차간 링 신호를 보내고, P단에서는 차량 신호를 비웁니다. 기본값은 꺼짐입니다. 계기판이 실제로 그리는지는 확인 전입니다.
- **Parallax 조향** · `ParallaxLaneAssist`로 고속 차로 중앙 보정을 끌 수 있습니다. 스위치와 관계없이 당근크루즈모드 2·3은 운전자 조향, 차로 변경, 회전 뒤 핸들이 풀릴 때 기본 조향을 씁니다. [조건과 유지 시간](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson#고속-차로-중앙-보정)
- **r2의 교차로 회전** · 회전이 끝날 때까지 현재 안내를 잠시 유지합니다. 외부 내비 경로를 쓸 때만 해당합니다.
- [당시 설치본 `098524bad`](https://github.com/TUNAISGOD/openpilot/commit/098524bad1c822c4bc4c4c80617a55f22834a542)의 패키지와 설치 정보는 [12월 24일 릴리스](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-6b0736467ff486baabe07650d2d6de08d2493ef3)에 있습니다.

[빌드 소스 `6b0736467`](https://github.com/TUNAISGOD/openpilot/commit/6b0736467ff486baabe07650d2d6de08d2493ef3) · [배포 내용과 검증 결과](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-6b0736467ff486baabe07650d2d6de08d2493ef3) · [12월 24일 변경 비교](https://github.com/TUNAISGOD/openpilot/compare/01b0109513bd605432231e78940f3bd89d01d11d...098524bad1c822c4bc4c4c80617a55f22834a542)

**12월 24일 · 젯슨 배포 8과 아이폰 핫스팟 다운로드**

- [서명 배포 8](https://github.com/TUNAISGOD/openpilot/releases/tag/nx4-jetson-8)은 r2가 늦어진 원인을 더 자세히 기록합니다. 모델과 주행 동작은 배포 7과 같습니다.
- 등록된 아이폰 핫스팟의 프록시로 젯슨 파일을 받을 수 있습니다. 일반 Wi-Fi에서는 지금처럼 바로 받습니다. [당시 릴리스 노트](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-2f2b7a98b10a3ef1fb9e4549c03aa6c7174797e5)

**12월 24일 · 콤마4 Vturn 유지 표시와 cam 색상 구분**

- 비전 커브(`Vturn`)를 비롯한 제한 사유가 **설정 속도보다 낮은 동안 계속** 보입니다. Parallax 개입, 앞차 추종, 속도 유지, 가속 페달 조작 중에도 사라지지 않습니다. 이 칸은 "지금 감속 중"이 아니라 "설정 속도보다 낮은 제한이 걸려 있음"을 뜻합니다.
- 제한 사유는 초록색 설정 속도 바로 오른쪽에 나옵니다. 하단의 `vNAVI`와 `NAVI`는 지금처럼 같은 자리에서 색만 다릅니다.
- 순정 내비 카메라의 `HDA cam`을 `cam`으로 바꿨습니다. 순정은 보라색, 외부 내비는 주황색입니다. `HDA section`·`HDA bump`·`HDA school`·`N cam`·`T cam`은 그대로입니다. [여덟 가지 가상 예시와 표시 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#콤마4-기본-화면에서-감속-확인)
- 콤마4 기본 화면만 바뀌었습니다. 큰 화면 HUD, 당근비전, 감속 제어, 설정, DBC와 젯슨은 그대로입니다.
- 직전 [설치본 `76bed0dee`](https://github.com/TUNAISGOD/openpilot/commit/76bed0dee36ada72d3d21286e6c684e58dbe0faa)에서 정상적인 증분 업데이트라면 실행 파일 91개 중 4개, XZ 18,681,824바이트를 받습니다. [수동 업데이트와 예상 시간](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates#평소-업데이트) 실기 설치와 화면은 미검증입니다.

[빌드 소스 `1f186a7b1`](https://github.com/TUNAISGOD/openpilot/commit/1f186a7b175d2cd9f829bcffc23cf2362a26ac4d) · [배포 내용과 검증 결과](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-1f186a7b175d2cd9f829bcffc23cf2362a26ac4d) · [직전 배포와 비교](https://github.com/TUNAISGOD/openpilot/compare/76bed0dee36ada72d3d21286e6c684e58dbe0faa...1ad80a3711582c2eca0ba5f6358dfc89ff7dd80a)

**12월 24일 · Parallax V4.2.14와 인터넷 없이 하는 젯슨 업데이트**

- [서명 배포 7](https://github.com/TUNAISGOD/openpilot/releases/tag/nx4-jetson-7)로 두 젯슨 모델의 Parallax 가중치를 V4.2.14로 바꿉니다. 카메라 영상을 처리하는 엔진은 그대로입니다. 당근웹에는 **Parallax V4.2.14**와 **Springbock NOO v8 r2 (PX V4.2.14)**로 나옵니다. [콤마4 가상 예시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#연결된-모델-확인) · [이전 버전과 가속 제안 비교](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson#가속-제안-비교)
- 원본에서 고친 지도 입력은 Navigation Alpha 전용이라 투싼에서는 쓰이지 않습니다. r2가 외부 내비 경로를 받는 기능은 그대로입니다.
- **원본에 '스스로 차로를 바꾸거나 회전할 수 있음', '잘못된 차로에서 진출하려 함'이라는 주의 사항이 추가됐습니다.** 핸들을 잡고 직접 확인하세요.
- 콤마4와 젯슨이 모두 업데이트돼야 두 모델을 고를 수 있습니다. 업데이트 후에는 주차 중에 [다시 선택](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson#nx4-ccnc와-grid8-모델-선택)하세요. 젯슨 설치에 성공하면 V4.2.12(배포 6)는 삭제되며 Git Pull로 되돌릴 수 없습니다.
- PC에서 콤마4에 젯슨 파일을 미리 저장하면 [인터넷 없이 젯슨에 설치](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates#인터넷-없이-젯슨-설치하기)할 수 있습니다. 받다 끊긴 파일도 자동으로 이어받습니다. 설치본 `76bed0dee`부터 적용됩니다.
- r2가 실패하거나 늦어지면 실제 처리 시간과 원인을 기록합니다. 모델 출력은 그대로입니다.
- 콤마4는 직전 [설치본 `16d76b209`](https://github.com/TUNAISGOD/openpilot/commit/16d76b209a0d457c4486d2928dc82263ac4f492d)에서 정상적인 증분 업데이트라면 실행 파일 91개 중 10개, XZ 35,301,280바이트를 받습니다. 젯슨 파일은 794,847,186바이트입니다. [설치 조건과 예상 시간](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates#평소-업데이트) 실기 설치, 젯슨 GPU와 USB 지연, 주행은 미검증입니다.

[빌드 소스 `848658b41`](https://github.com/TUNAISGOD/openpilot/commit/848658b4173d25340bfe24f2ec586d656162659e) · [배포 내용과 검증 결과](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-848658b4173d25340bfe24f2ec586d656162659e) · [직전 배포와 비교](https://github.com/TUNAISGOD/openpilot/compare/16d76b209a0d457c4486d2928dc82263ac4f492d...76bed0dee36ada72d3d21286e6c684e58dbe0faa)

**12월 23일 · Git Pull과 젯슨 연결 개선**

- 콤마4에 옛 기록이 남아 Git Pull이 반복해서 실패하던 문제를 고쳤습니다. 젯슨은 모델을 LS2로 바꾸지 않아도, 시동을 끈 상태에서도 설치할 수 있습니다. [당시 릴리스 노트](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-bb23014e2d7a9a254b20736c067af7362e9648e1)
- 주행 중 젯슨 모델로 합류하는 데 필요한 시간을 5초에서 2초로 줄이고, r2가 밀리면 보조 영상 전송을 잠시 쉽니다. [당시 릴리스 노트](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-47d0da786252aef7eabf21d579fbb9152177a593)
- 같은 방향으로 레버를 고정해도 진행 중인 내비 회전을 유지합니다. 고정 레버로 회전을 판단하는 시험 기능(`LeverTurnIntent`)은 기본으로 꺼져 있습니다. [당시 릴리스 노트](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-71c5954e7dd39c6e3b6dd0d166759c59ceae217c)

**12월 23일 · Parallax V4.2.12와 좌회전하는 앞차**

- [서명 배포 6](https://github.com/TUNAISGOD/openpilot/releases/tag/nx4-jetson-6)으로 두 젯슨 모델의 Parallax 가중치를 V4.2.12로 바꿨습니다. V4.2.14 배포가 이 버전을 대체했습니다.
- 직진·좌회전 겸용 차로에서 앞차가 좌회전할 때, 모델이 따라가려는 왼쪽 조향을 최대 3초 동안 줄입니다. `SignalAssistMode`가 **1 또는 2**이고 레인리스로 8–50km/h로 달리며 최근 8초 안에 초록 신호를 본 경우에만 작동합니다. 기본값 0에서는 달라지지 않습니다.
- **좌회전하려면 깜빡이를 켜세요.** 깜빡이 없이 돌면 좌회전이 잠깐 약해질 수 있습니다. [작동 조건과 한계](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-d3c4a7faef58cc33dcdf9987ae48e8c8700702d0)

[설치본 `a82a0cace`](https://github.com/TUNAISGOD/openpilot/commit/a82a0cacecbba34d75fc3f19459c70b8cb0a39df) · [배포 내용과 검증 결과](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-d3c4a7faef58cc33dcdf9987ae48e8c8700702d0)

**12월 23일 · Parallax V4.2.11, 가속 페달과 정차 보조**

- [서명 배포 5](https://github.com/TUNAISGOD/openpilot/releases/tag/nx4-jetson-5)로 두 젯슨 모델의 Parallax 가중치를 V4.2.11로 바꿨습니다. 이후 배포가 이 버전을 대체했습니다.
- 방지턱 등에서 가속 페달을 밟아 감속을 넘기면 **그 감속만** 무시합니다. 페달을 떼면 뒤따르는 카메라·구간·커브 감속은 다시 적용됩니다.
- 정차·출발 롱컨 보정(`StopGoLongAssist`)이 1 이상이면 정지 거리 안쪽에서 요구하던 최대 제동을 완화합니다. 조금 더 가까이 설 수 있습니다. 기본값 0에서는 달라지지 않습니다.
- 업데이트 중 남은 Git 훅을 실행하지 않고, 브랜치를 바꿀 때 고른 브랜치만 받습니다.

[설치본 `ac147518a`](https://github.com/TUNAISGOD/openpilot/commit/ac147518ae18cfabdad01205d04be26039feae0d) · [배포 내용과 검증 결과](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-852ba50438e22064c6d3d64da452163267f5deec)

**12월 23일 · 당근웹 Git Pull 창**

- 젯슨 USB가 준비되지 않았으면 파일부터 받아 검증하고, P단에서 시작한 Pull이면 준비된 뒤 이어서 설치합니다. 시작 상태와 보류 사유도 창에 나옵니다. [사용 방법](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates#평소-업데이트)

[설치본 `f541b159d`](https://github.com/TUNAISGOD/openpilot/commit/f541b159d1183feecfcaff514808fd781386d1e9) · [배포 내용](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-13bb968b6e73690026ddda0efe439a4c77afc54d)

**12월 23일 · Parallax V4.2.9와 Springbock NOO v8 r2**

- [서명 배포 4](https://github.com/TUNAISGOD/openpilot/releases/tag/nx4-jetson-4)로 두 젯슨 모델의 Parallax 가중치를 V4.2.9로 바꿨습니다. 이후 V4.2.11과 V4.2.12가 이 버전을 대체했습니다.

[설치본 `c512bbb17`](https://github.com/TUNAISGOD/openpilot/commit/c512bbb17e2e47f332932088efff6b040e541ef1) · [배포 내용과 검증 결과](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-f00c7f5d4b0ea99ccf6c17fc6d2b4cfa48a8b8e4)

**12월 23일 · 비전 커브 감속 시점과 콤마4 깜빡이 안내**

- 전방 비전이 커브 감속을 더 일찍 시작하고, 커브 안에서는 횡가속도 한도 안에서 추가 감속을 줄입니다. 기존 설정값과 기본값은 그대로입니다. [감속 방식과 한계](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving#전방-비전-커브-감속)
- Parallax 조향 중 한쪽 깜빡이를 켜면 콤마4에 `Blinker seen` 또는 `Car in Blindspot`이 뜹니다. 화면 표시만 추가했으며 차로 변경 판단은 바뀌지 않습니다. [좌우 깜빡이와 사각지대 가상 예시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#깜빡이와-사각지대-안내)
- 직전 [설치본 `7b1ac5b92`](https://github.com/TUNAISGOD/openpilot/commit/7b1ac5b92e8441d1b52dc98043e4f40cb2e86052)에서 정상적인 증분 업데이트라면 실행 파일 91개 중 5개만 받습니다. XZ 합계는 21,626,748바이트입니다. [수동 업데이트와 예상 시간](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates#평소-업데이트)을 참고하세요. 실기 설치와 주행은 미검증입니다.

[빌드 소스 `8c1abf079`](https://github.com/TUNAISGOD/openpilot/commit/8c1abf0793e64ed0f2ae5c80d34a28790c7be3d3) · [배포 내용과 검증 결과](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-8c1abf0793e64ed0f2ae5c80d34a28790c7be3d3) · [직전 배포와 비교](https://github.com/TUNAISGOD/openpilot/compare/7b1ac5b92e8441d1b52dc98043e4f40cb2e86052...fdb13ce12783a7ad2915bf86fb8c4422e1ca1676)

**12월 22일 · 콤마4 감속 사유와 목표 속도**

- 앞차 추종만으로 주황색 문구가 뜨지 않습니다. 감속 사유가 확인되면 영문 이름과 큰 숫자가 한 쌍으로 나옵니다. 표시 조건과 위치는 12월 24일 배포에서 바뀌었습니다. [현재 화면의 가상 예시와 표시 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#콤마4-기본-화면에서-감속-확인)에서 확인하세요.
- 순정 내비는 보라색, 외부 내비와 전방 비전은 주황색입니다. 비전 커브는 `Vturn`으로 구별합니다. 녹색 아크의 양 끝은 설정 속도 중앙에 맞췄습니다.
- 별도 설정은 없습니다. 직전 [설치본 `0175aa5bc`](https://github.com/TUNAISGOD/openpilot/commit/0175aa5bc461ff9789289c784edba58d1cfbac36)에서 정상적인 증분 업데이트라면 실행 파일 91개 중 4개만 받습니다. XZ 합계는 18,692,528바이트입니다. [수동 업데이트와 예상 시간](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates#평소-업데이트)을 참고하세요. 실기 설치와 주행은 미검증입니다.

[빌드 소스 `ccb139f34`](https://github.com/TUNAISGOD/openpilot/commit/ccb139f344e09f6977e2b59257073a78cb653234) · [배포 내용과 검증 결과](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-ccb139f344e09f6977e2b59257073a78cb653234) · [직전 배포와 비교](https://github.com/TUNAISGOD/openpilot/compare/0175aa5bc461ff9789289c784edba58d1cfbac36...7b1ac5b92e8441d1b52dc98043e4f40cb2e86052)

**12월 22일 · Springbock NOO v8 r2와 CCNC 계기판 차선 표시**

- [서명 배포 3](https://github.com/TUNAISGOD/openpilot/releases/tag/nx4-jetson-3)은 배포 2(PX421)가 설치된 페어링 기기용입니다. 주차 중 LS2와 CCNC의 USB 연결을 확인한 뒤 [당근웹 Git Pull](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates#평소-업데이트)을 실행하세요. 젯슨 설치가 끝나면 구형 NOO v8 엔진과 목록 항목이 제거됩니다. 구형 저장 선택은 LS2로 돌아갑니다.
- 당근웹 **도구 → 모델 변경 → 젯슨 모델 → 변경 → Springbock NOO v8 r2**에서 직접 확인해야 전환됩니다. [오른쪽 위 `SB NOO r2` 가상 화면](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#연결된-모델-확인)에서 실제 실행 모델과 별도 NOO 표시를 구분하세요. 경로에 따라 조향이 달라질 수 있는 실험 모델이며 실기 GPU·USB 지연·주행은 미검증입니다.
- [CCNC 계기판 순정형 표시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving#ccnc-계기판과-hud)를 켠 경우 좌우 차선 위치를 부드럽게 바꾸고, 1km/h 미만에서는 직전 표시를 유지합니다. r2를 선택하지 않아도 적용됩니다.

[빌드 소스 `995dfaf47`](https://github.com/TUNAISGOD/openpilot/commit/995dfaf473bcaba6826994ae006ea13180e80fc1) · [설치 조건과 복구 제한](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-995dfaf473bcaba6826994ae006ea13180e80fc1) · [직전 설치본과의 차이](https://github.com/TUNAISGOD/openpilot/compare/a32a3bdee500bc62d6000c0b322fbd80b8d52b59...f900e62c5cb1bcbc178ea6f0d7f7f67f049bfe4a)

### 함께 알아두면 좋은 표시

[콤마4 기본 화면](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#콤마4-기본-화면에서-감속-확인)은 설정 속도보다 낮은 제한이 걸려 있으면 그 사유와 목표 속도를 표시합니다. [대형 순정 지도 패널](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#6-지도-패널의-대기-문구)은 회전 중 IMU로 방향을 보완하고, 위치 신호가 돌아올 때 순정 방위로 부드럽게 복귀합니다.

[NX4 CCNC 젯슨 모델 선택](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson#nx4-ccnc와-grid8-모델-선택)에서 Parallax V4.2.14와 Springbock NOO v8 r2의 차이와 복귀 방법을 확인하세요. 당근크루즈모드 기본값은 **0**입니다.

[이전 배포판 `1d32817c`](https://github.com/TUNAISGOD/openpilot/commit/1d32817ca183e9b3c9e42d8398b9ee08f006bf08) · [한국어 릴리스 노트와 콤마4 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-1e5e7c05d7ba5ee188bd7c0c7b258ab3de0639d8) · [빌드 소스 `1e5e7c05`](https://github.com/TUNAISGOD/openpilot/commit/1e5e7c05d7ba5ee188bd7c0c7b258ab3de0639d8) · [당근웹 수동 Git Pull](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates)

### 이전 배포 내용

[배포판 `329053de`](https://github.com/TUNAISGOD/openpilot/commit/329053dea2fb11b77d39ff3472dc06fcaf5de29f) · [한국어 릴리스 노트와 콤마4 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-93544b2654aa4f1bd42b37f1a3f9425c35da15d5) · [빌드 소스 `93544b26`](https://github.com/TUNAISGOD/openpilot/commit/93544b2654aa4f1bd42b37f1a3f9425c35da15d5) · [당근웹 수동 Git Pull](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates)

2026년 12월 20일 [배포판 `a28425f7`](https://github.com/TUNAISGOD/openpilot/commit/a28425f7bcc9ff9a2adb34466a751eb7ae329364) · [한국어 릴리스 노트와 콤마4 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-48d903aaa98b7f1890e5f4655dec07e72d016b11) · [빌드 소스 `48d903aa`](https://github.com/TUNAISGOD/openpilot/commit/48d903aaa98b7f1890e5f4655dec07e72d016b11) · [당근웹 수동 Git Pull](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates)

CCNC 차선 표시나 차선 변경 차단을 쓰면 [VISION 카드](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#vision-카드)에서 표시용 인식 결과가 최신인지 확인할 수 있습니다. 왼쪽과 오른쪽 차선 표시는 각각 500ms가 지나면 만료됩니다. 설정 경로와 기본값, 차량 제어와 차선 변경 차단 동작은 그대로입니다. **실기 미검증**입니다.

### 12월 17일 배포 내용

2026년 12월 17일 [배포판 `057a0d1d`](https://github.com/TUNAISGOD/openpilot/commit/057a0d1de8b90d27b25275711da503a700542208) 기준입니다. [한국어 릴리스 노트와 콤마4 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-dbfdda5320ce91bd94d81266be352001c0f675be) · [빌드 소스 `dbfdda53`](https://github.com/TUNAISGOD/openpilot/commit/dbfdda5320ce91bd94d81266be352001c0f675be) · [당근웹 수동 Git Pull](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates)

당근웹 **Git Pull** 후 호환되는 Jetson Orin과 주차 중 USB로 연결하면 [LS2 Nav v2 A0](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson) 엔진을 자동으로 준비합니다. 기존 모델 선택은 유지됩니다. LS2를 쓰려면 준비가 끝난 뒤 당근웹에서 직접 선택하세요. [콤마4 가상 예시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display) · [내비와 차간거리](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving) · [Jetson 보조 인식](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson)

[LS2N A0 연결 화면 예시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display)

### 장치별 모델 선택과 연결 표시

당근웹 **도구 → 외부 주행 모델 → 모델 변경**에서는 **LS2 Nav v2 A0**와 **Springbok 1.0**을 정식 이름으로 표시합니다. 두 장치의 선택을 각각 저장할 수 있습니다. 기존 설정과 기본 내부 모델 CD210은 유지됩니다.

| 기능 | 확인할 수 있는 변화 |
|---|---|
| [LS2 Nav v2 A0](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson) | 주차 중 자동으로 준비됩니다. 직접 선택 후 실제로 연결되면 콤마4에 **LS2N A0**가 표시됩니다. |
| [콤마4 단독](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson) | **내부 주행 모델 → Scarab 1.0**을 선택하면 다음 시동에 내부 모델로 불러옵니다. |
| [Jetson Orin USB](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson) | 준비된 **Springbok 1.0**을 T6w5와 별도로 선택합니다. 저장한 이름과 실제로 연결된 모델을 구분합니다. |
| [콤마4 화면 예시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display) | `SCARAB`, `SCARAB ERROR`와 `Springbok`의 의미를 비교할 수 있습니다. |

Scarab과 Springbok은 NOO를 지원하지 않습니다. LS2는 지도 입력을 지원하며 실제 NOO 동작은 검증 전입니다. 주행 중 내부 모델 동시 대기 전환은 기존 T6w5와 CD210 조합에 한정됩니다. 새 모델의 실차 동작과 50ms 이내 처리는 아직 확인하지 않았습니다.

### 이전 배포판 `81e42e47`에서 이어지는 안내

2026년 12월 16일 [배포판 `81e42e47`](https://github.com/TUNAISGOD/openpilot/commit/81e42e47fbe5a2604a3e5a7bb685bb5f11a36496) 기준입니다. [한국어 릴리스 노트와 콤마4 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-3e0d086491257f7bf8b15620f55f6e75be548b95) · [빌드 소스 `3e0d0864`](https://github.com/TUNAISGOD/openpilot/commit/3e0d086491257f7bf8b15620f55f6e75be548b95) · [당근웹 수동 Git Pull](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates)

| 기능 | 확인할 수 있는 변화 |
|---|---|
| [당근웹 Mapbox](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Mapbox) | 새 선택을 기다리는 동안 `WAITING FOR ROUTE`, 교차로 확인 중에는 `CHECKING ROUTE`를 표시합니다. |
| [순정 내비 연동](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) | 재탐색이 시작되면 지난 방향을 지웁니다. 같은 쪽의 새 회전도 새로 확인합니다. |
| [콤마4 NOO](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display) | 이전 지도가 철회되면 초록 표시를 지웁니다. 새 모델용 지도가 유효해지면 다시 표시합니다. |
| [당근비전과 미니 HUD](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display) | 목표속도를 정한 감속 이유를 `VTURN`, `TURN`, `CURVE`, `RAMP` 등으로 구분합니다. |
| [확인 기록](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Logs) | 새 안내 대기와 위치·방향·운전자 개입 등으로 지도를 만들지 못한 경우를 구분합니다. |

수동 업데이트 후 당근웹을 새로고침하세요. 별도 설정은 추가하지 않았습니다. 기존 투싼 DBC·CAN 해석과 감속 목표, Jetlink 경고 및 조향 설정은 그대로입니다. 공개 전 PC에서 이전 버전의 주행 기록을 재생하고 ARM64 설치를 점검했습니다. 새 버전의 실차 동작은 아직 확인하지 않았습니다.

### 앞선 배포판 `9e5fc9ee`에서 이어지는 기능

| 기능 | 확인할 수 있는 변화 |
|---|---|
| [순정 안내와 NOO](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson) | 외부에서 제한속도만 전할 때 순정 경로를 모델 지도로 사용할 수 있습니다. |
| [완만한 회전](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) | 35~45도 사이의 완만한 길도 직진로와 구별되고 거리가 맞으면 연결합니다. |
| [연속 회전](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) | 반대 방향의 다음 후보도 같은 경로에서 반복 확인되면 앞 회전 통과 후 검토합니다. |
| [선택 정보 만료](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Mapbox) | 45초 뒤 회전 안내는 지우고 위치가 맞을 때만 접근선을 잠시 남깁니다. |
| [77 · 지연 기록](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Logs) | 주 모델과 USB의 단계별 시간을 콤마4에 임시 기록합니다. |
| [78 · 동시 통신](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson) | T6w5와 CCNC의 응답이 섞여도 주 응답으로 잘못 쓰지 않는지 시험했습니다. |
| [79 · USB 안정성](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson) | 주 요청을 먼저 처리하고 CCNC는 한 건씩 전송합니다. 보조 응답이 밀리면 보조 전송을 보류합니다. |
| [80 · 콤마4 지연 표시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display) | 최근 상태에 따라 주황색 `Link delay`와 `Link unstable`이 보입니다. |

투싼 DBC·CAN 해석과 선행차 제동 로직은 유지했습니다. 순정 계기판 신호등 테두리는 검증 전이라 포함하지 않았습니다. 주행 중 연결 상태와 모델 입력 여부는 각각 확인해야 합니다.

## 이전 버전의 변경점

| 번호 | 무엇이 달라졌나요? |
|---|---|
| [27 · 지도 복구](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) | 일시적인 연결 오류는 먼저 2초 뒤 재시도하고, 실패가 반복되면 간격을 최대 30초까지 늘립니다. |
| [28 · 빈 타일](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Mapbox) | 이전에 0바이트로 저장된 Mapbox 지도 조각을 다시 확인합니다. |
| [33 · 경로 확인 기록](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Logs) | 회전과 진출 안내를 확인하거나 해제한 이유를 로컬 로그에 남깁니다. |
| [34 · 분기와 합류](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display) | 콤마 속도 패널 위에 `FORK`·`MERGE`와 거리, 확인된 방향이 나타납니다. |
| [35 · 커브와 램프](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving) | 콤마4에서 확인한 `Curve`·`Ramp`·`Vturn` 등의 이름과 목표 속도가 설정 속도 오른쪽에 나옵니다. |
| [37 · 본체 업데이트](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates) | 주행 중에는 콤마4 본체 업데이트 버튼을 잠급니다. 당근웹과 복구 화면에서는 주차 여부를 직접 확인하세요. |
| [38 · 차로변경 음성](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving) | 첫 문장이 끝난 뒤 유효한 카운트만 재생합니다. 긴급 경고가 우선입니다. |
| [67 · 화면 진단](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Logs) | 콤마4 화면을 그리는 데 쓴 시간과 스레드 CPU 시간을 `uiC4`로 기록합니다. |

투싼 NX4의 DBC와 CAN 신호 해석, 속도·조향 제어 조건은 그대로입니다. 39번 정지 판단 변경은 제외했습니다. 이 버전은 PC에서 빌드와 회귀 시험을 마쳤으며 화면 그림은 가상 예시입니다.

## 앞선 배포에서 이어지는 기능

| 어디에서 | 무엇이 달라졌나요? |
|---|---|
| [당근웹 업데이트](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates) | 저장 이력이 짧은 기기도 지정한 원격 브랜치만 확인합니다. 현재 커밋에서 이어지는 변경만 수동으로 받습니다. |
| [터널과 지하주차장](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) | 콤마 위치가 끊기면 유효한 차량 좌표로 지도를 표시합니다. 방향이 없으면 북쪽을 위로 두고 점만 표시합니다. |
| [경로 표시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) | 지도가 차를 따라 부드럽게 움직입니다. 확인된 회전 뒤에는 최대 500m까지 선이 이어지고, 새 분기가 불명확하면 일찍 끊깁니다. |
| [진출과 합류](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) | 조건이 맞으면 `EXIT`, `RAMP`, `MERGE` 순서로 보입니다. 방향이 불확실하면 확정된 진출 표시를 숨깁니다. |
| [모델용 지도](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson) | 처리 시간이 짧으면 약 250ms 간격으로 갱신합니다. 500ms 이상 지난 지도는 사용하지 않습니다. |
| [주행 로그와 영상](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Logs) | 자동 외부 전송을 중단합니다. 기기 기록, 직접 선택한 전송과 다운로드는 유지됩니다. |

## 지금 확인하려는 것은 무엇인가요?

| 상황 | 열어볼 문서 |
|---|---|
| 설정 이름을 보고 어떤 기능인지 알고 싶어요 | [메뉴별 한국어 설명과 설정 키](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Settings) |
| LS2를 설치하고 선택하고 싶어요 | [LS2 Nav v2 A0 자동 설치와 모델 선택](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson) |
| 콤마4에서 ‘젯슨 지연’이 들렸어요 | [50ms 안내와 내부 모델 전환 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson) |
| 자동 방향지시등을 취소하거나 사각지대 경고를 확인하고 싶어요 | [ATC 방향지시등과 BSD 경고](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving) |
| 새 버전이 있어도 주차한 뒤 직접 받고 싶어요 | [처음 연결할 때와 다음 업데이트의 차이](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates) |
| 순정 안내를 기다리는데 지도가 북쪽을 향해요 | [진행 방향과 위치 점](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) |
| 멀리서 받은 첫 회전 때 NOO가 켜지나요? | [두 번의 위치 확인과 NOO 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson) |
| 지도에서 `CHECKING ROUTE`가 계속 떠요 | [회전 방향과 남은 거리 읽는 법](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) |
| 분기 앞에서 경로선이 끊기거나 직진선이 짧아요 | [지도 탐색 거리와 회전 후 경로 유지](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) |
| 순정 내비와 지도가 일치했는데 감속하지 않았어요 | [표시와 속도 제어의 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving) |
| 계기판의 주변 차량과 주황색 차선 표시가 궁금해요 | [CCNC 계기판과 차로변경](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving) |
| Springbok이 목록에서 선택되지 않아요 | [Jetson의 엔진 준비와 주차 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson) |
| 콤마4 단독으로 Scarab을 쓰고 싶어요 | [내부 모델 선택과 본체 표시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display) |
| 속도 아래에 색이 있는 글자가 떠요 | [주행 모드 네 가지와 배지가 사라지는 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#현재-속도-아래의-주행-모드) |
| 아이폰 핫스팟에서 지도가 늦거나 전송이 멈춰요 | [지도와 안내](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map#지도와-안내가-따로-보일-때) · [로그 전송](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Logs#아이폰-핫스팟에서-로그-전송) |
| 속도 위의 Carrot이 회색이거나 초록색이에요 | [Carrot 색상의 의미](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#parallax-자동-전환) · [모드 3 설정과 LFA 조작](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson#당근크루즈모드와-lfa) |
| T6w5를 골랐는데 콤마에 V8이 떠요 | [선택한 모델과 실행 중인 모델](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson) |
| NOO 배지 색이 바뀌거나 사라져요 | [NOO 배지의 의미](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson) |
| 영상과 로그를 같은 시간대로 받아 비교하고 싶어요 | [대시캠 원본 다운로드 및 분석](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Logs) |

## 패치 번호별 찾아보기

번호는 기능을 찾기 위한 분류입니다. 이 브랜치의 커밋에 변경이 들어 있으므로 과거 패치 파일을 다시 적용할 필요가 없습니다.

| 번호 | 포함된 기능 | 확인 위치 |
|---|---|---|
| 00 | Rust 통합, CCNC 계기판, 주변 차량 5슬롯, Jetson 보조 영상 처리와 카메라 전환 | [계기판](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving) · [Jetson](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson) |
| 01 | 카메라 구간 해제 직후 자동 재가속 억제 | [속도 제어](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving) |
| 02·07 | 로그 시각에 맞춘 영상·원본 로그 다운로드를 07에 통합 | [로그](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Logs) |
| 03 | 전방 레이더와 화면 속 차량이 잘못 연결되는 문제 개선 | [차량 표시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving) |
| 04·11 | NX4 도로 신호 해석, 빈 프레임 처리, 진출 신호 유지와 조건부 램프 감속 | [순정 신호](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving) |
| 08·09·10·12 | 중앙선 표시, 양쪽 황색 판정, 대향차 필터와 진행 중 차로변경 처리 | [차선](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving) |
| 16·17 | 순정 분기와 지도 대조, 영역 2, 리플레이 초기화, 외부 안내 우선순위 | [지도](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) |
| 18·19 | 지도에서 확인한 분기의 속도 후보, 본선에서 옆 진입로를 합류 경로로 보는 오류 보완 | [감속과 합류](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving) |
| 21~25 | 순정 신호 유효 시간, 도로 분류, 경로 번호, 감속 미선택 이유, 가상 감속 비교 | [오프라인 검증](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Logs) |
| 26-1~6 | 직진 연장, 회전 후 유지, 자동 배율, 공통 경로, 경로 변경·취소, 타일 캐시 | [경로 표시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) |
| 26-7 | 독립 영상과 안내 후보 비교 | [오프라인 검증](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Logs) |
| 26-8·9 | IC·JC 진출과 시내 연속 회전의 지도 연결 | [분기 표시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) |
| 27·28 | 네트워크가 복구되면 지도를 다시 요청하고 예전 빈 타일을 재확인 | [지도 복구](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) |
| 33 | 회전·진출을 보류하거나 확인·해제한 이유 기록 | [진단 기록 읽기](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Logs) |
| 34·35 | 분기·합류 안내와 커브·램프 속도 칸 분리, 콤마4 운전자 화면 공간 확보 | [주행 화면](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving) |
| 37 | 주행 중 콤마4 본체의 업데이트 버튼 비활성화 | [업데이트 방법과 예상 시간](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates) |
| 38 | 차로변경 첫 음성 안내 후 남은 카운트다운 재생 | [차로변경 안내](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving) |
| 67 | 콤마4 주행 화면을 그리는 시간과 CPU 사용 시간 기록 | [렌더링 진단](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Logs) |
| 순정 안내 4건 | 제한속도 단독 메시지 구별, 완만한 회전과 연속 회전 표시, 안내 만료 시 접근선 정리 | [지도 표시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) · [NOO](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson) |
| 77~80 | Jetlink 구간별 지연 기록, 주행 모델과 보조 통신의 우선순위 및 콤마4 지연 표시 | [Jetson 연결](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson) · [진단 기록](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Logs) |
| 배포 | 콤마4용 ARM64 실행 파일을 PC에서 빌드하고 수동 업데이트 때 무결성 확인 | [설치와 복구](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Updates) |
| 번호 외 | Jetson USB의 V8·T6w5 선택, 콤마4 모델명과 NOO 배지, 당근비전 | [모델과 화면](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson) |

## 적용 범위

- 05·06의 미확정 신호는 21~25에서 분석합니다. 14·15의 후측방 레이더 연구 결과로 자동 조향을 추가하지 않았습니다.
- 13번 자동추월·자동복귀와 20번 Google Drive·Road Viewer 자동 업로드는 보류 상태입니다.
- 21~25와 26-7은 PC에서 기록을 분석합니다. 검증 결과를 차량에 보내 속도나 조향을 변경하지 않습니다.
- 국내 지도 제공처의 데이터를 모델에 넣는 작업은 보류 중입니다. 차량 GPS 보조 표시와 500m 연장은 화면용이며, 모델용 256×256 지도에는 별도 기준을 적용합니다.
