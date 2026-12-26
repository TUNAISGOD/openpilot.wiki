# 당근웹 Mapbox 화면으로 보는 순정 내비 안내

[지도 켜는 방법](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) · [콤마4 본체와 NOO 색상](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display) · [감속 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving) · [기능별 목차](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST)

**당근웹 → 주행 화면 → 영역 2 → Mapbox**에서 아래 예시를 볼 수 있습니다. **내비게이션** 페이지에서도 같은 표시용 지도를 사용합니다. 처음에는 주차 상태에서 [vNAVI 경로주행 설정](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map)을 확인하세요.

![Mapbox 화면 읽는 법. 흰색은 주변 도로, 회색은 표시 경로, 흰 화살표는 차량입니다. TURN < 90 M은 약 90m 앞 좌회전 안내입니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/mapbox-guide.png)

번호, A·B 표시와 그림 바깥 설명은 이 안내를 위해 덧붙였습니다. 아래 지도는 가상의 도로입니다. 이미지를 누르면 크게 볼 수 있습니다.

## 1. 회전할 도로를 확인하는 동안

![가상 우회전 예시. A는 CHECKING ROUTE와 교차로 앞에서 끝나는 선, B는 TURN > 170 M과 오른쪽으로 이어진 선입니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/mapbox-turn.png)

**A와 B 모두 순정 내비가 알려 준 거리는 169m입니다.** 1km 미만에서는 10m 단위로 올림해 `170 M`으로 표시합니다. 달라진 것은 지도에서 어느 도로로 이어지는지 확인했는지입니다.

| 화면의 문구 | 읽는 방법 |
|---|---|
| `CHECKING ROUTE` | 회전할 길을 확인하고 있습니다. 확인 전에는 방향과 회전 거리를 숨깁니다. |
| `TURN > 170 M` | 방향과 거리가 맞는 우회전 도로를 확인했습니다. 회색 선이 오른쪽으로 이어집니다. |
| `TURN < 90 M` | 약 90m 앞 **좌회전** 도로를 확인했습니다. |
| `AHEAD 1.1 KM` | 아직 멀리 있는 안내입니다. 우선 거리만 보여 줍니다. |
| `WAITING FOR ROUTE` | 새 순정 경로 선택을 기다리고 있습니다. |

같은 방향의 분기가 가깝게 붙어 있거나, 순정 안내 거리와 지도상 교차로가 어긋나거나, 주변 지도 조각이 부족하면 도로 확인이 길어질 수 있습니다. A처럼 선이 교차로 앞에서 끝나도 목적지에 도착했다는 뜻은 아닙니다.

### 먼 곳에서 한 번 받은 회전 안내

순정 내비가 여러 회전을 미리 알려 준 뒤 근처에서 다시 보내지 않는 경우가 있습니다. 첫 회전을 멀리서 반복 수신하고 같은 경로가 다시 선택되면 225m 이내에서 교차로를 재확인할 수 있습니다. 도로가 여러 개이거나 유턴과 구별하기 어려우면 방향을 확정하지 않습니다.

[첫 회전 재확인 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) · [NOO에서 지도 입력을 확인하는 방법](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson)

### 글자가 각져 보일 때

![정지 이미지에서 차량 화살표 아래에 CHECKING ROUTE 문구가 보이는 가상 교차로입니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/mapbox-still.png)

정차 중이거나 움직이는 지도를 사용할 수 없을 때는 정지 이미지가 보일 수 있습니다. 글꼴과 문구 위치가 달라도 의미는 같습니다. 확인된 회전은 정차 중에도 새 거리 정보가 들어오면 숫자가 바뀔 수 있습니다.

### 다음 안내가 없어도 차가 가는 쪽을 위로 보여 줍니다

![가상 도로의 같은 지점. 왼쪽은 북쪽 고정 지도에 위치 점이 있고 오른쪽은 동쪽으로 주행하는 차의 진행 방향이 화면 위를 향합니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/mapbox-heading.png)

- **왼쪽**은 위치만 확인한 때입니다. 북쪽을 위로 두고 흰 점을 표시합니다.
- **오른쪽**은 동쪽으로 이동하는 방향까지 확인한 때입니다. 화살표가 화면 위를 향하도록 지도를 돌립니다. 진행 방향을 확인하는 데 다음 교차로 안내가 꼭 필요하지는 않습니다.
- 방향이 359°에서 1°로 바뀌면 짧은 쪽으로 이어집니다. 큰 폭으로 방향이 바뀌면 잘못된 중간 방향을 보여 주지 않도록 새 관측값을 적용합니다. 정차 중에는 유효한 기존 안내를 유지할 수 있습니다.

## 2. 우회전 전후에 지도가 따라오는 모습

![우회전 전에는 40m 안내와 오른쪽으로 꺾인 선이 표시되고 우회전 후에는 진입한 도로가 화면 위를 향합니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/mapbox-follow.png)

- **회전 전**에는 차가 다가가면서 남은 거리가 줄어듭니다. 이 예시의 36m는 `40 M`으로 보입니다.
- **회전 후**에는 새 진행 방향이 위로 오도록 도로와 경로선을 함께 돌립니다. 이미 통과한 회전 안내는 사라질 수 있습니다.
- **회전 뒤의 선**은 연결이 확인된 도로를 따라 최대 500m까지 이어집니다. 다음 분기를 정할 근거가 부족하면 그 앞에서 끊습니다. 화면에 500m 전부가 한 번에 보인다는 뜻은 아닙니다.

당근웹은 연속으로 받은 두 위치 사이를 부드럽게 그립니다. 위치 관측이 오래 끊기거나 갑자기 크게 바뀌면 두 지점을 억지로 잇지 않습니다. 주변을 보여 주는 기본 범위는 속도에 따라 300m, 600m, 1,000m로 달라지고 회전이 가까워지면 더 확대될 수 있습니다.

### 완만한 회전과 연속 안내

회전 각도가 35° 이상 45° 미만이면 직진로가 뚜렷하고 순정 안내와 지도 거리의 차이가 15m 이내인지 확인합니다. 같은 쪽에 다른 후보가 있으면 연결을 보류합니다. 좌회전 직후 우회전처럼 다음 안내가 일찍 들어와도 해당 분기가 도로와 맞아야 다음 선이 이어집니다.

### 길을 잘못 들거나 경로가 만료된 경우

![가상 경로 변경 예시. A는 차량 방향만 유지한 새 선택 대기, B는 교차로 진입 전까지 회색 선을 그린 도로 확인 상태입니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/mapbox-reroute.png)

A는 이전 안내가 끝나고 새 경로 선택을 기다리는 상태입니다. 순정 경로 선택 정보가 45초 동안 갱신되지 않으면 이전 회전·진출·연결로·합류 문구를 지웁니다. 위치와 진행 방향이 유효하면 차량 화살표를 유지합니다. 이전 접근로와 계속 일치할 때는 최대 12초 동안 전방 120m 안의 첫 분기 전까지 접근선이 남을 수 있습니다.

B는 안내와 지도 도로를 대조하는 상태입니다. 순정 내비가 새 경로를 보내더라도 주변 도로를 확인하기 전에는 이전 경로의 방향을 다시 표시하지 않습니다. 재탐색 신호가 들어오면 이전 안내를 지우며, 두 화면이 항상 순서대로 나타나지는 않습니다.

![가상 Mapbox 도식. 순정 안내 만료 후 지도 타일이 부족할 때는 접근선이 사라지고 같은 도로를 다시 확인하면 분기 전까지만 회색 선이 돌아옵니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/mapbox-approach-retry.png)

지도 타일이 일시적으로 부족하면 접근선을 숨깁니다. 마지막으로 차량 위치와 도로가 일치한 시점부터 **1.5초 이내**에 같은 도로를 다시 확인해야 접근선을 복원할 수 있습니다. 재시도할 때마다 시간이 늘어나지 않으며 이전 회전 방향과 진출 안내도 되살리지 않습니다.

이 선은 화면에만 쓰입니다. [모델이 순정 경로를 받는 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson)과 NOO 배지 색상은 별도로 확인하세요.

## 3. 고속도로 진출과 합류

### 진출하기 전

![가상 진출로 예시. A는 CHECKING ROUTE와 접근선, B는 EXIT > 300 M과 오른쪽 진출로를 잇는 선입니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/mapbox-exit.png)

`EXIT > 300 M`은 약 300m 앞 오른쪽 진출 안내입니다. 왼쪽 진출이면 `<`가 보입니다. 가까운 진출로가 두 개이거나 옆길을 구별하기 어려우면 A처럼 `CHECKING ROUTE`를 표시합니다.

### 연결로를 타고 본선에 합류할 때

![A는 굽은 연결로 위 RAMP 표시입니다. B는 본선과 만나는 지점 앞 MERGE 120 M 표시입니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/mapbox-ramp.png)

| 순서 | 화면 | 표시 조건 |
|---|---|---|
| 1 | `EXIT > 300 M` | 진출로의 방향과 거리를 지도에서 확인했습니다. |
| 2 | `RAMP` | 분기점을 지난 뒤 차량의 위치와 진행 방향이 해당 편도 연결로에 0.5초 이상 일치했습니다. |
| 3 | `MERGE 120 M` | 연결로 진입 후 받은 최근 합류 정보가 지도상 합류 지점과 맞습니다. 이 예시에서 남은 거리는 약 120m입니다. |

합류 정보는 2초 이내이며 지도에서 계산한 거리와의 차이가 30m 이내여야 합니다. `MERGE`에는 방향 화살표가 없습니다. 본선과 연결로가 나란히 이어지거나 근거가 부족할 때는 일부 단계가 생략됩니다. **이 문구만으로 차량의 자동 감속·조향·차로변경 여부를 알 수 없습니다.** [실제 감속 판단 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving)도 함께 확인하세요.

## 4. 터널과 지하주차장

### 차량에서 유효한 위치가 들어올 때

![왼쪽은 북쪽이 위인 지도 중앙의 흰 위치 점입니다. 오른쪽은 진행 방향을 나타내는 화살표입니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/mapbox-vehicle.png)

콤마의 위치가 끊겨도 지원 차량에서 유효한 좌표를 계속 받을 수 있으면 지도에 활용합니다. 차량 좌표는 관측 후 **2초 미만**인 것만 사용합니다.

- **흰 점**이 보이면 주차 중이거나 진행 방향을 확인하지 못한 상황일 수 있습니다. 북쪽이 위이며, 차가 어느 길로 나갈지는 그리지 않습니다.
- **화살표**는 진행 방향도 확인했을 때 보입니다. 회색 경로선은 해당 안내와 지도 도로를 연결할 수 있을 때 보입니다.

### 위치가 모두 끊겼을 때

![A는 LAST FIX와 배경만 남은 지도입니다. B는 현재 위치를 기다리는 중입니다 문구입니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/mapbox-loss.png)

차량 위치로 순정 안내 지도를 표시하던 중 같은 경로에서 위치가 잠시 끊기면, **마지막 차량 위치 관측 시점부터 최대 2.5초**까지만 배경을 유지할 수 있습니다. `LAST FIX`가 뜨면 차량 표시와 경로선을 숨깁니다. 이후에는 새 위치를 기다립니다.

지하에서 처음 목적지를 설정했을 때 양쪽 모두 좌표를 얻지 못했다면 처음부터 B가 보일 수 있습니다. 목적지 주소만으로는 현재 층이나 출구를 결정할 수 없습니다. 외부 연결이 없는 곳에서는 주변 지도 조각도 기기에 미리 저장돼 있어야 합니다.

## 5. 지도가 안 보일 때 확인 순서

일반 Wi-Fi나 등록된 아이폰 핫스팟을 쓰고 있다면 [콤마4가 지도와 안내를 따로 받는 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map#지도와-안내가-따로-보일-때)도 확인하세요. 이번 변경은 타일과 길찾기 통신에 적용합니다. 이 페이지의 지도 배치와 색상은 그대로입니다.

[설치본 `dfb69066b`](https://github.com/TUNAISGOD/openpilot/commit/dfb69066b5b18a3cd5a111849a827ff62c388ab6) · [한국어 릴리스 노트](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-68fde29149abbcb3bbad650fe902e96283ad962e)

핫스팟이 끊겼다가 돌아오면 이전에 저장된 지도 조각부터 사용합니다. 요청이 실패하면 2초, 4초, 8초, 16초, 이후 최대 30초 간격으로 다시 시도합니다. 이전 버전이 저장한 0바이트 Mapbox 타일은 연결할 수 있을 때 다시 확인합니다. 서버에도 해당 도로가 없다면 빈 배경이 유지될 수 있습니다.

`CHECKING ROUTE`가 오래 지속되면 [진단 기록 읽기](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Logs)에서 `mapsdTurn`의 보류 사유를 확인하세요. `tile_coverage`는 지도 범위 부족, `competing_junction`은 비슷한 분기가 여럿인 경우입니다. `confirmed`는 확인 성공, `cleared`는 확인 전 안내 해제입니다.

| 화면의 실제 문구 | 먼저 확인할 것 |
|---|---|
| 차량의 주행 화면이 켜지면 지도가 표시됩니다. | 콤마가 주행 화면으로 전환됐는지 확인합니다. |
| 목적지를 설정하거나 내비 안내를 시작하세요. | 순정 안내가 시작됐는지, 당근웹 목적지나 외부 내비가 우선하고 있는지 확인합니다. |
| 현재 위치를 기다리는 중입니다. | 콤마 또는 차량의 위치를 받을 때까지 기다립니다. |
| 지도 데이터를 불러올 수 없습니다. Mapbox 키와 인터넷 연결을 확인하세요. | 위치가 잡혀도 저장된 지도 조각이 없으면 인터넷과 유효한 지도 설정이 필요합니다. |
| 순정 내비 안내에 맞는 주변 도로를 확인하고 있습니다. | 차량 진행 방향과 안내 거리를 대조하는 중입니다. 바로 앞에 비슷한 분기점이 있는지 살펴보세요. |
| 현재 위치가 안내 경로에서 벗어났습니다. | 새 도로와 경로를 다시 확인할 때까지 이전 선을 숨길 수 있습니다. |
| 경로 계산 중 | 경로가 바뀌어 이전 안내가 사라진 상태입니다. 새 안내를 기다리세요. |

**당근웹 그림과 모델 입력은 구분해서 읽으세요.** 여기 있는 번호, 글자와 차량 위치 보조 표시가 256×256 모델용 지도에 그대로 들어가지는 않습니다. 모델이 경로 지도를 받는지는 [콤마4 NOO 배지 예시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display)에서 확인할 수 있습니다.

---

**재탐색·회전·진출 예시**는 [이번 배포의 표시 코드](https://github.com/TUNAISGOD/openpilot/blob/3e0d086491257f7bf8b15620f55f6e75be548b95/rust/crates/mapsd/src/display.rs)와 가상 도로로 만들었습니다. 실차 주행 사진이나 실제 위치가 포함되지 않았습니다.

**그 밖의 예시 제작 기준** · [TUNA-RUST 1823b5d0](https://github.com/TUNAISGOD/openpilot/commit/1823b5d009d62c319ef90ebfa299c9436daf1fce)의 [지도 렌더러](https://github.com/TUNAISGOD/openpilot/blob/1823b5d009d62c319ef90ebfa299c9436daf1fce/rust/crates/mapsd/src/renderer.rs), [안내 문구](https://github.com/TUNAISGOD/openpilot/blob/1823b5d009d62c319ef90ebfa299c9436daf1fce/rust/crates/mapsd/src/display.rs), [당근웹 지도 표시](https://github.com/TUNAISGOD/openpilot/blob/1823b5d009d62c319ef90ebfa299c9436daf1fce/openpilot/selfdrive/carrot/web/js/shared/map_follow.js)를 사용했습니다. 가상 도로에서 회전·진출 안내를 대조하고, 회전 후 위치와 연결로·합류 단계는 설명용으로 지정했습니다. 실제 차량의 사진, GPS 기록이나 실주행 검증 자료는 포함하지 않았습니다.

[지도 설정과 세부 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) · [콤마4 화면 읽는 법](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display) · [기능별 목차](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST)
