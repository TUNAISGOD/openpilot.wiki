# 콤마에서 원하는 시점에 TUNA-RUST 받기

[위키 홈](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST) · [GitHub 브랜치](https://github.com/TUNAISGOD/openpilot/tree/TUNA-RUST) · [변경 이력](https://github.com/TUNAISGOD/openpilot/commits/TUNA-RUST)

PC에서 개인 저장소에 변경을 올리고, 콤마에서는 주차 후 당근웹의 **git pull**을 누르는 방식입니다. 기기에 이미 Rust 기반 carrotpilot이 설치된 경우를 기준으로 설명합니다.

| 확인할 항목 | 기대하는 값 |
|---|---|
| GitHub 저장소 | `https://github.com/TUNAISGOD/openpilot.git` |
| 콤마의 브랜치 | `TUNA-RUST` |
| 이 문서에서 추가하는 원격 이름 | `tuna` |
| 콤마가 따라갈 원격 브랜치 | `tuna/TUNA-RUST` |

## 업데이트 후 달라지는 소리

콤마4에서 [Jetson 지연 음성](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson)과 [ATC 방향지시등 사용 중 사각지대 경고](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Driving)를 들을 수 있습니다. 별도 음원 다운로드나 Jetson 재설치는 필요 없습니다. 내부 모델의 동시 대기 기능은 기본으로 꺼져 있습니다.

## 평소 업데이트

**2026년 12월 26일 · 콤마4 주행 모드와 지도·로그 전송** · [설치본 `dfb69066b`](https://github.com/TUNAISGOD/openpilot/commit/dfb69066b5b18a3cd5a111849a827ff62c388ab6) · [한국어 릴리스 노트](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-68fde29149abbcb3bbad650fe902e96283ad962e) · [배지 가상 예시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#현재-속도-아래의-주행-모드)

**젯슨 배포 8을 사용 중이면 콤마4만 업데이트합니다.** 모델을 다시 선택할 필요가 없습니다.

1. P단 주차 후 주행 보조를 끄고 당근웹 **도구 → Git Commands**에서 `TUNA-RUST`를 확인한 뒤 **Git Pull**을 한 번 누르세요.
2. 기존 실행 파일이 정상이면 `1f5eeef89`에서 56개를 재사용하고 XZ 35개, 81,709,324바이트(77.92 MiB)를 받습니다. `27e4ada1b`에서는 54개를 재사용하고 XZ 37개, 88,331,804바이트(84.24 MiB)를 받습니다.
3. **COMMA4** 검증과 설치 결과를 확인하고 안내에 따라 주차 중 재부팅하세요. 정상 복귀 후 설치 버전 `dfb69066b`을 확인하세요. 실패하면 오류를 확인하고 기존 정상 버전을 유지하세요.

| 시작 버전 | 소스·패키지 다운로드와 준비 | 검증·설치·재부팅과 정상 복귀 | 총 예상 시간 |
|---|---|---|---|
| `1f5eeef89` | 1~2.5분 | 2~4분 | 약 3~7분 |
| `27e4ada1b` | 1~2.5분 | 2~4분 | 약 3~7분 |

20~50Mbps 연결과 젯슨 배포 8 설치를 가정한 추정입니다. PC 빌드 시간은 제외했습니다. 실기에서는 저장장치 속도, 네트워크와 재시도에 따라 달라집니다. 전체 압축으로 전환하면 262,708,834바이트(250.54 MiB)를 받아야 하므로 더 걸릴 수 있습니다.

두 시작 버전 모두 설치 후 재부팅했다면 등록된 아이폰 핫스팟과 실행 중인 프록시 앱을 통해 Git과 패키지를 받을 수 있습니다. 앱이 응답하지 않으면 직접 연결로 일반 핫스팟 데이터가 쓰일 수 있습니다. 새 버전의 [지도 타일·길찾기](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Map#지도와-안내가-따로-보일-때)와 [로그 전송](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Logs#아이폰-핫스팟에서-로그-전송)은 재부팅 후 확인하세요.

### 젯슨이 아직 배포 8이 아닐 때

이때는 같은 Git Pull에서 젯슨 파일도 받으므로 아래 조건을 먼저 확인하세요.

[젯슨 서명 배포 8](https://github.com/TUNAISGOD/openpilot/releases/tag/nx4-jetson-8) · [배포 7의 V4.2.14 안내](https://github.com/TUNAISGOD/openpilot/releases/tag/nx4-jetson-7) · [모델 표시 가상 예시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#연결된-모델-확인)

**배포 6 이하라면 콤마4와 젯슨을 함께 업데이트합니다.** 한쪽만 바뀌면 V4.2.14 모델을 고를 수 없습니다. 배포 7과 8은 모델이 같습니다. **젯슨에 설치하면 이전 배포가 삭제되며 Git Pull로 돌아갈 수 없습니다.**

1. 직전 설치본이 `16d76b209`이면 젯슨 모델을 미리 바꾸지 않아도 됩니다. **`8214bd943`이면 먼저 LS2 Nav v2 A0로 바꾸고** [아래 준비 명령](#8214bd943에서-올릴-때만-한-번-실행)을 한 번 실행하세요. 당근웹에 "젯슨 수신기 업데이트 필요"가 나올 때도 LS2로 바꾼 뒤 다시 누르거나 젯슨 수신기를 한 번 교체해야 합니다.
2. 완전히 정차한 P단에서 주행 보조 해제와 `JetlinkMode=0`을 확인하세요. `16d76b209`부터는 시동을 끈 상태에서도 됩니다. 젯슨 전원과 USB 연결을 유지하고 설치 중에는 시동을 켜지 마세요.
3. 젯슨은 서명 배포 2–7 가운데 하나가 설치된 페어링 기기여야 합니다. 젯슨 `/run/carrot-data`에 **약 3.6GiB 이상** 여유를 두세요. 콤마4에도 젯슨 파일을 받은 뒤 1GiB가 남아야 합니다.
4. **도구 → Git Commands**에서 브랜치가 `TUNA-RUST`인지 확인한 뒤 **Git Pull**을 누르세요. 콤마4가 받는 XZ는 `76bed0dee`에서 87개, 175,734,980바이트(167.59 MiB), `16d76b209`에서 87개, 175,734,980바이트(167.59 MiB)입니다. 젯슨 파일은 794,857,426바이트(758.04 MiB)입니다.
5. **COMMA4**와 **JetSON** 결과를 따로 확인하고 안내에 따라 주차 중 재부팅하세요. 재부팅할 때까지는 LS2만 쓸 수 있습니다. 미확인으로 표시되면 재부팅 전에 USB와 젯슨 상태를 확인하세요.
6. 두 장비가 정상 복귀하면 [모델을 다시 선택](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson#nx4-ccnc와-grid8-모델-선택)하고 `PX 4.2.14` 또는 `SB NOO r2` 표시를 확인하세요. 배포 6 이하에서 올리면 이전 선택이 이어지지 않습니다.

20–50Mbps에서 다운로드와 준비는 **약 4–10분**, 검증·설치·필요한 재부팅과 정상 복귀는 **약 3–6분**, 합계 **약 7–16분**으로 추정합니다. 젯슨 파일을 미리 저장했다면 약 4–9분, 콤마4만 업데이트하면 위 표의 시작 버전을 확인하세요. PC 빌드 시간은 제외했습니다. 저장 장치·통신 상태, 젯슨의 엔진 조립과 재시도에 따라 달라지며 실기 시간은 미측정입니다.

콤마4가 전체 압축을 받아야 하는 경우 약 250.22 MiB를 받으며, 젯슨까지 합쳐 총 약 7–16분을 예상합니다. 되돌리기 전에 [복구 제한](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson#nx4-ccnc와-grid8-모델-선택)을 먼저 확인하세요.

### 8214bd943에서 올릴 때만 한 번 실행

자동 Git Pull을 끄고 주차한 상태에서 콤마4에 SSH로 접속해 실행하세요. 새 커밋을 미리 받기만 하며 설치된 버전은 바꾸지 않습니다. `LINKED`가 나오면 Git Pull을 누르고, 나오지 않으면 누르지 말고 출력 내용을 확인하세요. 이전 릴리스 노트에 있는 명령은 그 뒤에 나온 배포까지 이어지지 않을 수 있으므로 이 명령을 쓰세요.

```sh
cd /data/openpilot
git fetch --no-tags --refmap= --depth=$(($(git rev-list --first-parent --max-count=50 --count HEAD)+18)) tuna refs/heads/TUNA-RUST
git merge-base --is-ancestor HEAD FETCH_HEAD && echo LINKED
```

### 인터넷 없이 젯슨 설치하기

차에서 인터넷이 느리거나 끊길 때를 위해, PC에서 콤마4로 젯슨 파일을 미리 보내 둘 수 있습니다. **설치본 `76bed0dee` 이상에서 누르는 Git Pull부터** 인터넷 없이 설치됩니다. 그보다 이전 버전이면 콤마4 업데이트에 인터넷이 한 번 필요하지만, 미리 저장한 젯슨 파일은 다시 받지 않습니다.

1. PC와 콤마4를 같은 네트워크에 연결합니다. 젯슨 배포 파일 5개를 한 폴더에 두고 [`stage_comma_cache.py`](https://github.com/TUNAISGOD/openpilot/blob/76bed0dee36ada72d3d21286e6c684e58dbe0faa/tools/jetlink/nx4_ccnc/pull_update/stage_comma_cache.py)를 실행하세요. Windows에서는 WSL에서 실행합니다.
2. 먼저 `--dry-run`을 붙여 확인하고, 이상이 없으면 빼고 다시 실행합니다. 중간에 끊기면 같은 명령으로 이어서 보냅니다.
3. 도구가 인터넷 없이 설치할 수 있다고 알리면 **Git Pull**을 누르세요. 콤마4는 ‘오프라인 · 업데이트 확인 안 함’으로 나오고 젯슨 설치만 진행합니다.

콤마4에 설치된 버전에 들어 있는 젯슨 배포만 설치할 수 있습니다. 도구가 아직 포함하지 않는다고 알리면 콤마4를 인터넷에 연결해 Git Pull을 한 번 눌러 콤마4부터 업데이트하세요. 주차 확인, 서명과 해시 검사는 온라인일 때와 같고, 설치에 성공하면 그 배포의 파일만 지웁니다. 받다 끊긴 파일은 자동으로 이어받습니다. 실제 기기에서는 아직 확인하지 않았습니다.

### 아이폰 핫스팟으로 젯슨 파일 받기

설치본 `01b010951`부터 콤마4에 등록된 아이폰 핫스팟에 연결되어 있으면 a-Shell 프록시로 젯슨 파일을 받습니다. 핫스팟 프로필과 실행 중인 프록시가 필요합니다. 일반 Wi-Fi에서는 지금처럼 GitHub에서 바로 받습니다. [사용 조건](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-2f2b7a98b10a3ef1fb9e4549c03aa6c7174797e5)

### Git Pull 창에 나오는 안내

[설치본 `f541b159d`](https://github.com/TUNAISGOD/openpilot/commit/f541b159d1183feecfcaff514808fd781386d1e9)부터 적용됩니다.

| 상황 | 창에서 보이는 동작 |
|---|---|
| 젯슨 USB가 아직 준비되지 않음 | 1%에서 기다리지 않고 파일부터 받아 검증합니다. P단에서 시작했고 USB가 준비되면 이어서 설치합니다. |
| 55%에서 ‘다운로드 완료’로 보류 | 실패가 아닙니다. 표시된 사유를 해결하고 이어하기를 누르세요. 받은 파일은 다시 받지 않습니다. |
| `JetlinkMode`가 0이 아님 | `JetlinkMode`를 0으로 바꾸라고 안내합니다. |

USB가 준비되지 않으면 젯슨 버전을 알 수 없어, 이미 최신이어도 약 795MB를 먼저 받을 수 있습니다.

### 지난 버전에서 추가된 기능과 조건

**2026년 12월 23일 · Git Pull 반복 실패 수정과 모델 전환 없는 젯슨 업데이트** · [설치본 `16d76b209`](https://github.com/TUNAISGOD/openpilot/commit/16d76b209a0d457c4486d2928dc82263ac4f492d) · [한국어 릴리스 노트와 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-bb23014e2d7a9a254b20736c067af7362e9648e1)

**2026년 12월 23일 · 젯슨 USB 경합 완화와 주행 중 합류 2초** · [설치본 `8214bd943`](https://github.com/TUNAISGOD/openpilot/commit/8214bd943507e3d56998d481374fec80d696d8ce) · [한국어 릴리스 노트와 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-47d0da786252aef7eabf21d579fbb9152177a593)

**2026년 12월 23일 · 내비 회전 유지와 고정 레버 회전 판단 시험 기능** · [설치본 `04e979234`](https://github.com/TUNAISGOD/openpilot/commit/04e979234f323f6b6597d833df24c0986ba6a508) · [한국어 릴리스 노트와 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-71c5954e7dd39c6e3b6dd0d166759c59ceae217c)

**2026년 12월 23일 · Parallax V4.2.12와 좌회전하는 앞차** · [설치본 `a82a0cace`](https://github.com/TUNAISGOD/openpilot/commit/a82a0cacecbba34d75fc3f19459c70b8cb0a39df) · [한국어 릴리스 노트와 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-d3c4a7faef58cc33dcdf9987ae48e8c8700702d0) · [젯슨 서명 배포 6](https://github.com/TUNAISGOD/openpilot/releases/tag/nx4-jetson-6)

**2026년 12월 23일 · Parallax V4.2.11, 가속 페달과 정차 보조** · [설치본 `ac147518a`](https://github.com/TUNAISGOD/openpilot/commit/ac147518ae18cfabdad01205d04be26039feae0d) · [한국어 릴리스 노트와 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-852ba50438e22064c6d3d64da452163267f5deec) · [젯슨 서명 배포 5](https://github.com/TUNAISGOD/openpilot/releases/tag/nx4-jetson-5)

**2026년 12월 23일 · 당근웹 Git Pull 창** · [설치본 `f541b159d`](https://github.com/TUNAISGOD/openpilot/commit/f541b159d1183feecfcaff514808fd781386d1e9) · [한국어 릴리스 노트와 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-13bb968b6e73690026ddda0efe439a4c77afc54d)

**2026년 12월 23일 · Parallax V4.2.9와 Springbock NOO v8 r2** · [설치본 `c512bbb17`](https://github.com/TUNAISGOD/openpilot/commit/c512bbb17e2e47f332932088efff6b040e541ef1) · [한국어 릴리스 노트와 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-f00c7f5d4b0ea99ccf6c17fc6d2b4cfa48a8b8e4) · [젯슨 서명 배포 4](https://github.com/TUNAISGOD/openpilot/releases/tag/nx4-jetson-4)

**2026년 12월 23일 · 비전 커브 감속 시점과 콤마4 깜빡이 안내** · [설치본 `fdb13ce12`](https://github.com/TUNAISGOD/openpilot/commit/fdb13ce12783a7ad2915bf86fb8c4422e1ca1676) · [한국어 릴리스 노트와 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-8c1abf0793e64ed0f2ae5c80d34a28790c7be3d3) · [가상 예시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#깜빡이와-사각지대-안내)

**2026년 12월 22일 · 콤마4 감속 사유와 목표 속도** · [설치본 `7b1ac5b92`](https://github.com/TUNAISGOD/openpilot/commit/7b1ac5b92e8441d1b52dc98043e4f40cb2e86052) · [한국어 릴리스 노트와 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-ccb139f344e09f6977e2b59257073a78cb653234) · [가상 예시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#콤마4-기본-화면에서-감속-확인)

**2026년 12월 22일 · Springbock NOO v8 r2와 CCNC 계기판 차선 표시** · [설치본 `f900e62c5`](https://github.com/TUNAISGOD/openpilot/commit/f900e62c5cb1bcbc178ea6f0d7f7f67f049bfe4a) · [한국어 릴리스 노트와 콤마4 ARM64 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-995dfaf473bcaba6826994ae006ea13180e80fc1) · [젯슨 서명 배포 3](https://github.com/TUNAISGOD/openpilot/releases/tag/nx4-jetson-3)

1. 젯슨은 서명 배포 2(PX421)가 설치된 페어링 기기여야 합니다. `/run/carrot-data`에 **약 3.5GiB 이상** 확보하세요. 초기 검사는 약 2.7GiB만 확인합니다.
2. 완전히 정차한 P단에서 EPB 체결, 주행 보조 해제와 `JetlinkMode=0`을 확인하세요. **도구 → 모델 변경 → 젯슨 모델 → 변경**에서 LS2 Nav v2 A0로 돌아가고, CCNC와 LS2의 USB 연결을 확인합니다. r2를 선택한 상태에서는 이후 젯슨 업데이트가 보류됩니다.
3. 전원과 USB를 유지하고 **도구 → Git Commands → Git Pull**을 누릅니다. **COMMA4**와 **JetSON** 결과를 따로 확인하세요. 순간적인 정지 신호 상실이나 젯슨 상태 `warning`으로 설치가 보류될 수 있습니다. 미확인으로 표시되면 재부팅 전에 USB와 서비스 상태를 확인하세요.
4. 준비 완료 안내에 따라 주차 중 재부팅하세요. 젯슨만 보류됐다면 LS2와 CCNC를 확인하고 Git Pull을 다시 실행하세요. 설치가 끝나면 구형 NOO v8 엔진은 제거됩니다. r2를 쓰려면 [젯슨 모델 선택](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson#nx4-ccnc와-grid8-모델-선택)에서 직접 전환하고 [`SB NOO r2` 표시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#연결된-모델-확인)를 확인하세요.

20–50Mbps에서 약 1.05GB를 새로 받는 경우 **총 약 6–15분**으로 추정합니다. 다운로드·준비 약 4–10분과 검증·설치·재부팅·정상 복귀 약 2–5분을 합친 시간입니다. PC 빌드는 제외했으며 네트워크, 캐시와 엔진 재조립 속도에 따라 다릅니다. 이번 실험 배포의 실기 Git Pull, r2 GPU 검사, USB 실시간 지연과 주행은 미검증입니다.

### 이전 배포별 안내

**2026년 12월 21일 · 콤마4 감속 표시와 대형 순정 지도** · [배포판 `aacfc6a1`](https://github.com/TUNAISGOD/openpilot/commit/aacfc6a1d911f075863fa14523c8c8b6fdf99115) · [한국어 릴리스 노트와 콤마4 ARM64 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-a0d446ca9937adb2597d996ecc33e56806d48e4e)

주차 후 **도구 → Git Commands → Git Pull**을 실행하고 **COMMA4**가 정상 복귀하면 [기본 화면의 감속 표시](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Display#콤마4-기본-화면에서-감속-확인)를 확인하세요. 콤마4 패키지 약 250 MiB의 다운로드·준비는 약 1–3분, 검증·설치·정상 복귀는 약 1–3분으로 총 **2–6분**을 예상합니다. 20–50 Mbps 기준의 추정입니다. 기존 젯슨 패키지를 아직 받지 않았다면 두 장비가 모두 정상 복귀하는 데 총 **4–10분**을 예상합니다.

**2026년 12월 21일** · [배포판 `7b6885ec`](https://github.com/TUNAISGOD/openpilot/commit/7b6885ec2dcd6ac13207b56c0bf056cc5974b271) · [한국어 릴리스 노트와 콤마4 ARM64 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-3b1f911ac138164286e4dfb49f1ca08b6581e928) · [NX4 젯슨 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/nx4-jetson-2)

Parallax 4.2.1은 주차 상태에서 LS2 Nav v2 A0와 CCNC가 Jetlink USB로 연결된 뒤 **도구 → Git Commands → Git Pull**을 눌러 준비합니다. 진행 창에서 **COMMA4**와 **JetSON**을 각각 확인하고, 두 장비가 정상 복귀하면 P단에서 모델을 선택하세요. 콤마4 약 250 MiB와 젯슨 약 207 MiB를 모두 받을 때 다운로드·준비 약 2–5분, 검증·설치·정상 복귀 약 2–5분으로 총 4–10분을 예상합니다. 20–50 Mbps에서의 추정이며 실측과 다를 수 있습니다. 기존 분리형 Springbock NOO v8은 이 릴리스에서도 같은 가중치를 사용합니다.

아래에는 이전 배포와 공통 수동 업데이트 절차를 함께 안내합니다.

2026년 12월 17일 [배포판 `057a0d1d`](https://github.com/TUNAISGOD/openpilot/commit/057a0d1de8b90d27b25275711da503a700542208) · [한국어 릴리스 노트와 ARM64 패키지](https://github.com/TUNAISGOD/openpilot/releases/tag/tuna-c4-dbfdda5320ce91bd94d81266be352001c0f675be)

당근웹 **Git Pull** 후 호환되는 Jetson Orin과 주차 중 USB로 연결하면 [LS2 Nav v2 A0](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson) 엔진을 자동으로 준비합니다. 기존 모델 선택은 유지됩니다. LS2를 쓰려면 준비가 끝난 뒤 당근웹에서 직접 선택하세요.

**기존 T6w5와 내부 모델 선택은 유지됩니다.** 업데이트만으로 Springbok 엔진이 Jetson에 설치되지는 않습니다. 복귀 후 당근웹을 새로고침하고 [장치별 모델 선택 방법](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson)을 확인하세요.

이미 위 표대로 연결돼 있다면 이 절만 따라 하세요.

콤마4는 PC에서 미리 컴파일한 ARM64 실행 파일을 받습니다. Git에 기록된 빌드 커밋, 파일 목록과 SHA-256을 검사한 뒤 설치합니다. 콤마4에서 Rust를 다시 컴파일하지 않습니다.

| 이미 TUNA-RUST를 사용하는 경우 | 당근웹에서 받기·준비 | 재부팅과 서비스 복귀까지 총 예상 시간 |
|---|---|---|
| 기존 방식에서 첫 전환 | 소스 약 1~3분 | 재부팅 중 패키지 다운로드와 설치를 포함해 약 3~8분 |
| 과거 배포 예시 · `61d465ba`에서 업데이트 | 소스와 패키지 약 1~4분 | 약 2~6분 |
| `81e42e47`에서 Scarab 파일까지 처음 받기 | 소스와 패키지 약 2~8분 | 약 4~13분 |

기존 자산을 재사용하고 안정적인 네트워크를 사용할 때의 추정입니다. 249.2 MiB는 과거 배포 당시의 전체 묶음 용량입니다. 이미 설치된 Scarab 파일 121.6 MiB는 다시 받을 필요가 없습니다. 젯슨에 LS2 원본과 엔진이 모두 없으면 별도로 약 757MiB를 다운로드합니다. 첫 주차 연결 시 전송과 엔진 준비에 추가로 약 5~20분을 예상합니다. 실측 전 추정이며 젯슨이 기존 모델에 다시 연결될 때까지 주차 상태를 유지하세요. 최초 설치, 느린 핫스팟, 공간 부족이나 다운로드 재시도 때는 더 걸립니다. 첫 전환은 재부팅 후에도 인터넷 연결이 필요합니다. PC에서 빌드하는 시간은 포함하지 않았습니다.

콤마4가 주행 상태이면 본체 **설정 → 기기 → update openpilot** 버튼을 사용할 수 없습니다. 누른 채 주행 상태로 바뀌어도 요청을 보내지 않습니다. 신호 대기처럼 잠시 정차해도 주행 상태가 유지될 수 있습니다. 주행을 종료하면 업데이트 진행 상태에 맞게 버튼이 돌아옵니다. 이 제한은 본체 버튼에 적용됩니다. 당근웹과 6999 복구 화면에서는 아래 주차 절차를 지켜 주세요.

1. 주차하고 주행 보조를 해제합니다. 네트워크와 전원이 유지되는 상태에서 작업합니다.
2. 당근웹의 **자동 업데이트**를 끄고 **업데이트 후 자동 재부팅**을 **재부팅 안 함**으로 설정합니다. 이 설정은 기기마다 확인합니다.
3. **도구 → Git Commands**에서 현재 저장소와 브랜치를 확인한 뒤 **git pull**을 누릅니다. 업데이트 결과와 받은 커밋을 확인합니다.
4. 새 버전을 받았으면 주차 중 재부팅합니다. 콤마4는 다음 시작 때 검증된 실행 파일을 설치합니다. 정상 화면이 뜬 뒤 버전을 확인합니다. 이미 최신이면 업데이트를 위해 재부팅할 필요가 없습니다.

당근웹에서 업데이트 유무를 확인해도 얕은 복제본의 소스가 자동으로 바뀌지 않습니다. 수동 Pull을 누르면 현재 브랜치에 연결된 원격 브랜치만 가져옵니다. 새 버전이 기존 커밋에서 이어지는지 확인하기 위해 필요한 만큼 이력을 더 받습니다. 첫 부모 기준 65개 범위에서 확인할 수 없거나 이력이 갈라진 경우 기존 코드를 유지하고 중단합니다. 이때는 브랜치와 추적 대상을 확인하세요.

GitHub에 새 커밋이 생긴 시점, 콤마가 코드를 받은 시점, 새 빌드가 실행되는 시점은 서로 다릅니다. 젯슨 서버는 유지하고 호환 장치에서 LS2 엔진을 자동으로 준비합니다. [Jetson 모델 선택](https://github.com/TUNAISGOD/openpilot/wiki/TUNA-RUST-Jetson)은 별도로 확인하세요.

### 콤마4 본체 설정의 업데이트 버튼

![왼쪽은 주행 중 비활성화된 update openpilot 버튼, 오른쪽은 주행 종료 후 대기 상태의 버튼을 그린 가상 예시](https://raw.githubusercontent.com/wiki/TUNAISGOD/openpilot/images/tuna/c4-update.png)

이 그림은 본체 설정에 있는 버튼을 비교한 예시입니다. 이 브랜치의 소스를 받으려면 위의 당근웹 **도구 → Git Commands → git pull**을 이용하세요.

### 재부팅 후 콤마4에서 확인할 내용

| 화면 또는 `/tmp/tuna-c4-install.log`에 보이는 문구 | 현재 단계 |
|---|---|
| `TUNA C4: preparing the update` | 인터넷 연결을 유지하세요. 이전 설치에 따라 시작 화면이 다를 수 있습니다. |
| `8/91 binaries` | `098524bad`에서 실행 파일 8개를 증분으로 받는 예시입니다. 기기의 기존 파일에 따라 개수가 달라집니다. |
| `downloading the release` | GitHub에서 전체 묶음을 가져옵니다. |
| `verifying the ARM64 package` | 압축 파일과 내부 실행 파일의 목록과 해시를 확인합니다. |
| `preparing assets` | 필요한 경우 기기에 포함된 모델·라이브러리를 준비합니다. |
| `installed the verified runtime` | 설치를 마쳤습니다. 본체와 당근웹이 정상적으로 열리는지 확인합니다. |
| `restored the checkout` | 기존 버전으로 돌아갔습니다. 로그와 네트워크를 확인한 뒤 다시 시도하세요. |

## 최초 한 번만 연결하기

기존 로컬 패치 브랜치와 공개 브랜치의 파일이 같아도 Git 이력이 다를 수 있습니다. 처음에 공개 브랜치를 따로 연결해 둬야 다음부터 **git pull**로 업데이트할 수 있습니다. 다른 저장소에서 운용 중인 `origin` 주소는 그대로 둡니다.

### 1. 기존 설치 상태와 백업 확인

아래는 콤마의 SSH 셸에서 실행하는 명령입니다. 사용 중인 코드와 기기 전용 변경, 다른 로컬 브랜치 등 보존할 내용은 먼저 PC에 별도로 백업하세요. 기기의 [빌드 후 정리 작업](https://github.com/TUNAISGOD/openpilot/blob/TUNA-RUST/rust/tools/device_cleanup.sh)이 다른 브랜치와 이전 이력, 오래된 설치본을 정리할 수 있습니다. 기기 안에 만든 태그만으로는 복구를 보장할 수 없습니다.

```sh
cd /data/openpilot
git status --short --branch
git branch -vv
git remote -v
git rev-parse HEAD
df -h /data
```

- 변경 파일, 미추적 파일 또는 별도의 로컬 커밋이 있으면 먼저 검토하고 백업합니다. 전환을 위해 변경을 강제로 지우지 마세요.
- 당근웹 자동 업데이트와 별도로 **시스템 → 소프트웨어 → 소프트웨어메뉴활성화**(`SoftwareMenu`)가 켜져 있으면 기기 업데이트 프로세스도 동작할 수 있습니다. 수동으로만 관리하려면 해당 설정과 이미 대기 중인 업데이트를 확인합니다.
- 당근웹의 **change branch**는 원격 저장소 주소를 추가하는 기능과 다릅니다. `tuna`나 `TUNA-RUST`가 이미 있다면 아래 새 연결 명령을 반복하지 말고, 주소와 추적 대상을 먼저 확인하세요.

### 2. 개인 저장소의 브랜치 연결

기존 Rust 설치에서 처음 연결할 때만 실행합니다. 아래 명령은 다른 업데이트가 진행 중이거나 변경 파일 또는 대기 중인 설치본이 있으면 전환을 중단합니다. 첫 연결에서는 필요한 파일을 GitHub에서 더 받을 수 있습니다.

```sh
(
  set -eu
  cd /data/openpilot
  exec 9>"${CARROT_REPO_LOCK_PATH:-/tmp/carrot_repo_update.lock}"
  flock -n 9
  test ! -e /data/safe_staging/finalized
  test ! -e /data/safe_staging/.runtime-update-journal.json
  changes=$(git status --porcelain)
  test -z "$changes"
  test -z "$(git branch --list TUNA-RUST)"
  git remote add -t TUNA-RUST tuna https://github.com/TUNAISGOD/openpilot.git
  git fetch --no-tags --depth=1 --filter=blob:none tuna refs/heads/TUNA-RUST:refs/remotes/tuna/TUNA-RUST
  git switch --track -c TUNA-RUST tuna/TUNA-RUST
  git rev-parse --abbrev-ref --symbolic-full-name '@{upstream}'
  git status --short --branch
)
```

마지막 두 명령에서 `tuna/TUNA-RUST`와 `## TUNA-RUST...tuna/TUNA-RUST`를 확인합니다. 중간에 실패하면 먼저 `git status -sb`와 `git remote get-url tuna`로 실제 상태를 확인합니다. 주소가 일치하고 새 로컬 브랜치가 아직 없으면 중단 원인을 해결한 후 원격 추가 단계를 건너뛰고 다시 받을 수 있습니다.

전환에 성공하면 주차 중 재부팅해 설치를 마칩니다. 이후에는 위의 **평소 업데이트** 절차를 사용하세요.

## 받은 버전과 실행 버전 대조

```sh
cd /data/openpilot
git status -sb
git rev-parse HEAD
cat rust/.device-built
```

`HEAD`는 받은 배포 커밋이며 `rust/.device-built`는 설치된 버전입니다. 두 값이 일치하고 정상 화면이 뜨는지 확인합니다. 실행 파일을 만든 소스 커밋은 배포 커밋의 바로 앞에 있으며 `rust/tuna-c4-manifest.json`의 `source_commit`에서 확인할 수 있습니다.

**패키지 검증이 실패하면** 새 도우미는 소스 전환 전에 중단합니다. 부팅 중 설치가 중단되면 다음 시작 때 미완료 변경을 복구하고 설치를 재시도합니다. 설치가 실패하면 기존 실행 버전으로 소스를 되돌릴 수 있는지 검사합니다. 이전 설치가 없거나 수정한 파일과 충돌하면 자동 복구가 어려울 수 있습니다. 이때는 주차 상태에서 6999 복구 화면과 네트워크, 여유 공간을 확인하세요. 첫 업데이트 때 Wi-Fi 연결이 늦어지면 다운로드를 재시도합니다. 이전 버전으로 돌아왔다면 인터넷 연결을 확인하고 당근웹에서 다시 Git Pull을 누르세요. 재부팅 전까지 이번 설치 결과를 `/tmp/tuna-c4-install.log`에서 확인할 수 있습니다. [패키지 제작과 검증 방법](https://github.com/TUNAISGOD/openpilot/blob/TUNA-RUST/rust/tools/tuna-c4.md)

**업데이트가 거절될 때** 이 버전의 당근웹은 [추적 브랜치 확인](https://github.com/TUNAISGOD/openpilot/blob/TUNA-RUST/rust/crates/carrot-server/src/git_config/repair.rs) 후 [단순 전진 병합](https://github.com/TUNAISGOD/openpilot/blob/TUNA-RUST/rust/tools/device_stage_update.sh)을 시도합니다. 로컬과 원격 이력이 갈라졌다면 자동으로 합치지 않습니다. 이때 `git reset`, `git sync`, `reset repo`로 해결하려 하면 보존하려던 변경을 잃을 수 있습니다. 현재 브랜치와 백업을 먼저 확인하세요.
