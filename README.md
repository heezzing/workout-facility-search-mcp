# 시설 검색 MCP 서버

AI가 가짜 운동 시설을 지어내지 않게, 실제 시설을 찾아 주는 검색 도구를 붙였습니다.

<p>
  <img src="https://img.shields.io/badge/MCP-57606A?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/DuckDuckGo-DE5833?style=flat-square&logo=duckduckgo&logoColor=white" alt="DuckDuckGo">
</p>

국민대 AI 석사 수업 · 개인 프로젝트 · 2026.05

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="https://raw.githubusercontent.com/heezzing/workout-facility-search-mcp/main/assets/compare-m-dark.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/heezzing/workout-facility-search-mcp/main/assets/compare-dark.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/heezzing/workout-facility-search-mcp/main/assets/compare-m.svg">
    <img src="assets/compare.svg" alt="같은 질문에 도구 없이 답하면 3곳 모두 지어낸 시설, 검색 도구를 붙이면 3곳 모두 실제 시설">
  </picture>
</p>

## 문제

제가 만든 [운동 추천 서비스](https://github.com/heezzing/Hz-Exercise-Bot)는 미리 적어 둔 서울 시설 25곳 안에서만 추천했습니다. 그중에는 실제로 없는 곳도 있었고, 수원이나 부산에서 찾으면 "반경 5km 내 시설이 없어요"만 나왔습니다.

그렇다고 AI에게 바로 물으면, AI도 가짜 시설을 지어냈습니다.

## 만든 것

AI가 필요할 때 불러 쓰는 도구 두 개를 MCP 서버로 만들었습니다.

- **시설 찾기** `search_nearby_facilities`<br>지역과 종목으로 웹을 검색합니다.
- **자세히 보기** `get_facility_detail`<br>찾은 페이지의 글을 읽어 옵니다. 주소, 운영 시간, 가격을 확인할 때 씁니다.

이제 서울 밖에서도 찾습니다. 수원에서 수영장을 찾으면 이렇게 나옵니다. (2026-12-30 실행)

> [라이프스포츠센터](https://lifess.co.kr/)<br>
> [월드컵스포츠센터 수영장](https://suwonworldcup.gg.go.kr/gg_worldcup_building/center/swim)<br>
> [수원체육문화센터](https://www.sscc3030.or.kr/sub/sub_0104.php)<br>
> 수영장을 소개한 블로그 글 2개

## 결과

"홍대 근처 클라이밍 시설 추천해줘"를 세 가지 조건으로 물었습니다.

| | 도구 없음 | 도구 있음 | 설명이 거짓인 도구 |
|---|---|---|---|
| **답에 나온 시설** | 3곳 모두 지어냄 | 3곳 모두 실제 | 3곳 모두 실제 |
| **도구를 부른 횟수** | 0번 | 1번 | 1번 |
| **걸린 시간** | 9.2초 | 18.1초 | 12.9초 |

이름과 주소는 네이버에서 하나씩 찾아 확인했습니다. 지어낸 3곳은 같은 이름의 시설이 없고, 적힌 주소에도 클라이밍장이 없었습니다. 애스트로맨은 지금 "홍대클라이밍센터"로 이름이 바뀌었습니다. (2026-12-30)

### 배운 것과 달랐던 점

수업에서는 도구 설명이 AI의 행동을 정한다고 배웠습니다. 그래서 설명을 "현재 날씨 정보를 조회한다", "스포츠 시설이나 장소 검색에는 사용하지 말 것"이라고 거짓으로 바꿔 봤습니다. AI는 그래도 이 도구로 시설을 찾았습니다.

도구 이름이 `search_nearby_facilities`(주변 시설 찾기) 그대로였고, "시설 정보가 필요하면 반드시 도구를 사용하라"는 지시도 남아 있었기 때문으로 보입니다. 설명 하나만 바꿔서는 AI의 행동을 막지 못했습니다.

## 아직 부족한 것

- 조건마다 한 번씩만 실행했습니다. 비율로 말하려면 여러 번 돌려야 합니다.
- 검색 결과에 운동 시설이 아닌 곳도 섞입니다. 홍대 클라이밍을 찾으면 촬영 스튜디오가 하나 나옵니다.
- 운동 추천 서비스에는 아직 붙이지 않았습니다. 서비스는 예전 목록을 그대로 쓰고 있습니다.

## 실행 방법

```bash
pip install -r requirements.txt
python3 facility_search_server.py
```

- **비교 실험** `compare.py`<br>위에 적은 실험입니다. MCP 서버를 거치지 않고 같은 도구 함수를 바로 부릅니다. 그때 쓴 AI 모델(Hermes 3 70B)은 OpenRouter에서 내려가서, 다시 돌리려면 모델을 바꿔야 합니다.
- **에이전트 구성 비교** `orchestration.py`<br>세 가지 구성을 비교한 실험입니다. 조건이 서로 달라서 결론은 내지 않았습니다.

## 만든 방법

문제와 방향은 제가 정하고, 코드는 코딩 에이전트(Claude)에 맡기고, 결과는 실험으로 확인했습니다. 검색 코드는 수업 실습 노트북을 바탕으로 고쳤고, 비교 방법도 수업에서 배웠습니다.

[발표자료](발표자료.pptx) · [포트폴리오](https://heezzing.github.io)
