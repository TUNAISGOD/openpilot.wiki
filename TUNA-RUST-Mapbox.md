# 당근웹 Mapbox 화면으로 보는 순정 내비 안내

[지도 켜는 방법](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) · [콤마4 본체와 NOO 색상](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display) · [감속 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving) · [기능별 목차](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST)

**당근웹 → 주행 화면 → 영역 2 → Mapbox**에서 아래 예시를 볼 수 있습니다. **내비게이션** 페이지에서도 같은 표시용 지도를 사용합니다. 처음에는 주차 상태에서 [vNAVI 경로주행 설정](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map)을 확인하세요.

![Mapbox 화면 읽는 법. 흰색은 주변 도로, 회색은 표시 경로, 흰 화살표는 차량입니다. TURN < 90 M은 약 90m 앞 좌회전 안내입니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/mapbox-guide.png)

번호, A·B 표시와 그림 바깥 설명은 이 안내를 위해 덧붙였습니다. 아래 지도는 가상의 도로입니다. 이미지를 누르면 크게 볼 수 있습니다.

## 1. 우회전인데 물음표가 남는 이유

![같은 170m 우회전 상황 비교. 왼쪽은 물음표가 있고 회색 선이 교차로 전에 끊깁니다. 오른쪽은 물음표가 없고 선이 오른쪽으로 꺾입니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/mapbox-turn.png)

**A와 B 모두 순정 내비가 알려 준 거리는 169m입니다.** 1km 미만에서는 10m 단위로 올림해 `170 M`으로 표시합니다. 달라진 것은 지도에서 어느 도로로 이어지는지 확인했는지입니다.

| 화면의 문구 | 읽는 방법 |
|---|---|
| `? TURN > 170 M` | 약 170m 앞 **우회전** 정보를 받았습니다. 어느 도로로 꺾는지 확인하는 중입니다. |
| `TURN > 170 M` | 방향과 거리가 맞는 우회전 도로를 확인했습니다. 회색 선이 오른쪽으로 이어집니다. |
| `TURN < 90 M` | 약 90m 앞 **좌회전** 도로를 확인했습니다. |
| `TURN ? 90 M` | 방향 자리에 물음표가 있으면 좌우 어느 쪽인지 아직 정할 수 없습니다. |

**물음표는 일정 시간이 지나면 사라지는 표시가 아닙니다.** 같은 방향의 분기가 가깝게 붙어 있거나, 순정 안내 거리와 지도상 교차로가 어긋나거나, 주변 지도 조각이 부족하면 계속 남을 수 있습니다. A처럼 회색 선이 교차로 앞에서 끝나도 그 지점이 목적지라는 뜻은 아닙니다.

### 1km 전에 받은 회전인데 가까워져도 물음표가 남는다면

순정 내비가 회전을 미리 한 번에 알려 주고 가까워져도 다시 보내지 않는 경우가 있습니다. 예를 들어 첫 좌회전을 1km 앞에서 반복해서 받은 뒤 같은 경로가 계속 확인되면 225m 이내에서 교차로를 다시 찾습니다. 같은 방향의 도로가 여러 개이거나 유턴과 구별하기 어려우면 계속 `? TURN`으로 표시될 수 있습니다.

[첫 회전 재확인 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) · [NOO에서 지도 입력을 확인하는 방법](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson)

### 글자가 각져 보일 때

![정지 지도에서 픽셀 글씨로 표시한 물음표와 TURN > 170 M. 차량 아래에 문구가 있습니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/mapbox-still.png)

정차 중이거나 움직이는 지도를 사용할 수 없을 때는 정지 이미지가 보일 수 있습니다. 이때 글꼴과 문구 위치가 조금 달라집니다. 물음표의 뜻은 같습니다. 정차 중에도 같은 회전에 대해 새 거리 정보가 들어오면 숫자가 바뀔 수 있습니다.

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

### 45초가 지나면 회전선은 어떻게 되나요?

![가상 지도 왼쪽에는 TURN 우회전 170m와 교차로를 잇는 회색 선이 있고, 오른쪽에는 안내 문구 없이 첫 분기 앞까지만 선이 남습니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/mapbox-expiry.png)

A는 순정 안내와 지도의 우회전이 일치한 상태입니다. B는 선택 경로 정보가 45초 동안 갱신되지 않아 안내가 만료된 예시입니다. 이때 `TURN`·`RAMP`·`MERGE`를 지웁니다. 유효한 위치가 이전 접근로와 맞으면 최대 12초 동안 전방 120m 이내에서 첫 분기 앞까지만 선이 남습니다. 위치만 확인되면 도로 배경만 보일 수 있습니다. 배율도 달라질 수 있습니다.

이 선은 화면에만 쓰입니다. [모델이 순정 경로를 받는 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson)과 NOO 배지 색상은 별도로 확인하세요.

## 3. 고속도로 진출과 합류

### 진출하기 전

![진출로 대조. A는 ? EXIT > 300 M으로 직진 접근선만 표시됩니다. B는 EXIT > 300 M으로 회색 선이 우측 출구로 이어집니다.](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/mapbox-exit.png)

`EXIT > 300 M`은 약 300m 앞 오른쪽 진출 안내입니다. 왼쪽 진출이면 `<`가 보입니다. 가까운 진출로가 두 개이거나 옆길을 구별하기 어려우면 A처럼 물음표가 남을 수 있습니다.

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

핫스팟이 끊겼다가 돌아오면 이전에 저장된 지도 조각부터 사용합니다. 요청이 실패하면 2초, 4초, 8초, 16초, 이후 최대 30초 간격으로 다시 시도합니다. 이전 버전이 저장한 0바이트 Mapbox 타일은 연결할 수 있을 때 다시 확인합니다. 서버에도 해당 도로가 없다면 빈 배경이 유지될 수 있습니다.

그림과 같이 `? TURN`이 계속 나타나면 [진단 기록 읽기](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Logs)에서 `mapsdTurn`의 보류 사유를 확인하세요. 예를 들어 `tile_coverage`는 지도 범위 부족, `competing_junction`은 비슷한 분기가 여럿인 경우입니다. 물음표가 사라졌다면 `confirmed`와 `cleared`를 구분하세요. 후자는 안내가 확인되기 전에 사라진 경우입니다.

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

**예시 제작 기준** · [TUNA-RUST 1823b5d0](https://github.com/TUNAISGOD/openpilot/commit/1823b5d009d62c319ef90ebfa299c9436daf1fce)의 [지도 렌더러](https://github.com/TUNAISGOD/openpilot/blob/1823b5d009d62c319ef90ebfa299c9436daf1fce/rust/crates/mapsd/src/renderer.rs), [안내 문구](https://github.com/TUNAISGOD/openpilot/blob/1823b5d009d62c319ef90ebfa299c9436daf1fce/rust/crates/mapsd/src/display.rs), [당근웹 지도 표시](https://github.com/TUNAISGOD/openpilot/blob/1823b5d009d62c319ef90ebfa299c9436daf1fce/openpilot/selfdrive/carrot/web/js/shared/map_follow.js)를 사용했습니다. 가상 도로에서 회전·진출 안내를 대조하고, 회전 후 위치와 연결로·합류 단계는 설명용으로 지정했습니다. 실제 차량의 사진, GPS 기록이나 실주행 검증 자료는 포함하지 않았습니다.

[지도 설정과 세부 조건](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map) · [콤마4 화면 읽는 법](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display) · [기능별 목차](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST)
