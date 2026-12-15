<!-- CARROT:GENERATED schema="1" locale="ko" group="VEH_RADAR" param="EnableRadarTracks" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 레이더트랙,SCC레이더설정(0)

**메뉴:** 차량·하드웨어 \> 레이더

---

<!-- CARROT:SETTING:BEGIN EnableRadarTracks -->
<a id="EnableRadarTracks"></a>

## 레이더트랙,SCC레이더설정(0)

`EnableRadarTracks`

-2: VOACC 비전 only 시험 -1: 비전매치 없이 SCC 항상 사용, SCC 없으면 비전 0: SCC 종거리·상대속도 항상 사용, SCC 없으면 비전 1: SCC 없이 프런트 레이더 비전매치, 실패하면 비전 2: 프런트 레이더 + 저속 SCC 비전매치, 실패하면 비전 3: 프런트 레이더 비전매치 실패 시 SCC 사용(같은 차를 전방·코너 레이더가 옆 차로에서 보면 제외), SCC 없으면 비전 ※ 새 비전은 prob 0.40 이상, 모든 SCC는 횡좌표 미사용 ※ 레거시 Mando 32/64슬롯 자동 지원

<!-- CARROT:AUTO:BEGIN EnableRadarTracks -->
<!-- CARROT:AUTO:SOURCE facts="fed0dc1e56802fc63a2faf137fd691402fea1fd5166ae669dbd2c5884509ca4f" semantic="0aab8f5fa0c29c37fd4b650cd2a25ffe0451f1c62b9f8fcbcb386721f8c81218" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** `0`
- **범위:** `-2` ~ `3`
- **변경 단위:** `1`
- **메뉴:** 차량·하드웨어 \> 레이더
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END EnableRadarTracks -->

<!-- CARROT:MANUAL:BEGIN EnableRadarTracks -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END EnableRadarTracks -->

<!-- CARROT:SETTING:END EnableRadarTracks -->
