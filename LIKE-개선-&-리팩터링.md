## 문제상황
- 현재 게시글 검색 기능을 LIKE로 구현하였으나, 점차 게시글 데이터가 증가 되면서 LIKE 검색은 성능 이슈가 발생할 것으로 예상이 되었습니다.
    
## 해결방안
- Elasticsearch
- MySQL FULL TEXT SEARCH

## 의견 조율
- 기술적인 첼린지로 Elasticsearch를 해보면 좋겠지만 우리 서비스의 핵심기능에 집중하자는 의견이 있어서 MySQL FULL TEXT SEARCH 를 이용해도 현재는 충분할 것으로 예상이 되었습니다.

## 의견 결정
- 현재는 MySQL FULL TEXT SEARCH로 적용과 동시에, 기존 코드를 리펙토링 하면서 성능 또한 개선 되었습니다.
```
적용 전 / 전용 후 - Jemeter 부하 테스트
데이터 6000~7000개 더미 데이터 넣어 놓은 상황
TITLE 검색, 페이징 처리
Number of Threads(users) : 100
Ramp-up period (seconds) : 10
```
            
### 적용 전 평균 122ms
<img width="867" alt="스크린샷 2022-07-29 오후 10 12 38" src="https://user-images.githubusercontent.com/39722357/182204048-1dc29bdd-6f5a-4cbc-a79f-78fc0fc0eee8.png">
<img width="885" alt="Untitled (1)" src="https://user-images.githubusercontent.com/39722357/182204700-0cddc6ea-6060-4bcc-8d3c-913fcf54bda1.png">

### 적용 후 평균 64 ms  ( 속도 2배 차이 )            
<img width="868" alt="스크린샷 2022-07-29 오후 10 20 02" src="https://user-images.githubusercontent.com/39722357/182204110-f9b1534b-47e7-47f1-99eb-a38ab9c5bf71.png">

<img width="863" alt="Untitled (2)" src="https://user-images.githubusercontent.com/39722357/182204793-5861e5d5-1ec4-4626-b603-ef1c8de924ed.png">

- 처음에 분기 처리 했던 코드들을 Querydsl을 적용하면서 코드의 가독성이 좋아졌습니다.

<img width="438" alt="Untitled (3)" src="https://user-images.githubusercontent.com/39722357/182205040-b57fbff4-8a79-4601-abea-39574f77158e.png">

- Count 쿼리를 사용해서 TotalElements 를 반환해 주었는데, 서비스 특성상 무한 스크롤에 필요한 last 값만 보내주면 되었기에 Page값에서 Slice를 리턴해 주도록 하여 불필요한 쿼리를 줄였습니다.

<img width="945" alt="Untitled (4)" src="https://user-images.githubusercontent.com/39722357/182205088-6427141b-f315-40ba-bc3f-bafd33cd6523.png">

- FULL TEXT SEARCH를 위해 FULL TEXT INDEX를 적용하였고, MATCH~AGAINST를 사용하기 위해 Spring에서 MySQL의 함수를 사용할 수 있도록 설정해 주었습니다.


#### 추후에 FTS(Full Text Search)의 성능 이슈가 발생하면 Elasticsearch를 도입하는 것도 고려하고 있습니다.