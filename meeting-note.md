# 2025-05-19 (Sun)
### ideation  
- target client는 전/월세 시장을 전문으로 하는 공인중개사이므로 고객군의 업무흐름을 상정하고 시나리오를 고안
- 전/월세를 구하러 공인중개사를 방문한 손님의 특징 및 요구사항 (예상)
  - features: 연령, 직업
  - requirements: 보증금, 월세, 관리비
  - option: 위치, 치안, 편의시설
  - 고객의 특징에 따른 필터링 기능을 제공할 수 있으면 좋겠지만, 서비스의 초기단계에서는 필터링을 위한 데이터 수집이 어려우므로 나중에 다시 고려하기로 함
  - 요구사항과 옵션 사항이 정렬조건으로 동작할 수 있음

### implement
- PoC 단계에서 어떤 정보들로 빠른 필터링 기능을 제공할 것인가 (정렬 우선순위에 따라)
  - 매물타입(빌라, 오피스텔, 주택 등)
  - 보증금, 월세
  - 공급면적, 전용면적
- Backend
  - 각 조건값에 따라서 자동으로 정렬해서 매물들을 제공하는 api
  - pagination 고려
- Frontend
  - 어떤 UI, UX로 정렬기능을 제공할 것인가 리서치 + ProtoTyping
  - 실데이터 기준으로 진행

### Proof of Concept
- BE API와 Front View를 합쳐 배포
- 배포환경 및 아키텍쳐 구성은 추후 작업


# 2025-05-25 (Sun)
- Backend
  - crawl된 전체 매물 리스트을 호출하는 API 개발
  - 고민
    - pagination 자체는 어려운 것이 아니다. 다만 매번 호출할때마다 몇만건의 데이터를 가져오는건 굉장히 비효율적이다.
    - 매물들마다 index를 부여해놓고 pagination 요청정보에 따라 가져오는 기능이 필요함.
    - 그런데, 필터링 조건을 바꾸면 전체 매물의 순서가 달라지므로 index를 부여하는게 의미가 없는것 같습니다.
    - 어떻게 해결해볼 수 있을까요?
  - 해결방법
    - 질문주신게 offset방식으로 데이터를 조회할 때 일어나는 성능문제에 대해 말씀해주신거같은데 [offset vs non-offset](https://taegyunwoo.github.io/tech/Tech_DBPagination)
    - 데이터 조회에서 where을 사용해서 다중조건을 처리하고 마지막 정렬방식에 대해서 cursor(non-offset)방식으로 처리하는게 좋아보입니다
    - 프론트에서 마지막으로 받은 데이터에 대한 내용을 쿼리 스트링으로 `GET /listings?cursor_deposit=300000&cursor_id=12345` 이런 방식으로 요청하면 이걸 기반으로 백엔드에서 데이터베이스를 조회하면 될 것같습니다
    - mysql 쿼리문을 예시로 들면
    - ```sql
      SELECT *
      FROM Listings
      WHERE gu IN ('마포구', '구로구')
        AND price_type = '전세'
        AND building_type = '빌라'
        AND (deposit > 300000 OR (deposit = 300000 AND id > 12345))
      ORDER BY deposit ASC, id ASC
      LIMIT 20;
     - 이렇게 해결이 가능할 것 같습니다