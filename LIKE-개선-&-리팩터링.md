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
```

            
            ### 적용 전
            
            ![적용 전 평균 122ms](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/557f0441-7a41-4ca4-8e40-bcb0cdd390ee/_2022-07-29__10.12.38.png)
            
            적용 전 평균 122ms
            
            ### 적용 후 ( 속도 2배 차이 )
            
            ![적용 후 평균 64 ms ](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2d54cd82-962a-46c5-af19-f43477335f98/_2022-07-29__10.20.02.png)
            
            적용 후 평균 64 ms 
            
    - 추후에 FTS(Full Text Search)의 성능 이슈가 발생하면 Elasticsearch를 도입하는 것도 고려하고 있습니다.
    - 적용함으로써 어떤점이 달라졌는지? ( 흐름 이나 설명 )
        - 처음에 분기 처리 했던 코드들을 Querydsl을 적용하면서 코드의 가독성이 좋아졌습니다.
        
        ![적용전 코드](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7ce14fe8-5f6c-4fbf-8848-11d77e1f8900/Untitled.png)
        
        적용전 코드
        
        ![적용 후](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/07e06e2e-40eb-44ec-8516-23aa77aa5ac5/Untitled.png)
        
        적용 후
        
        - Count 쿼리를 사용해서 TotalElements 를 반환해 주었는데, 서비스 특성상 무한 스크롤에 필요한 last 값만 보내주면 되었기에 Page<?> 값에서 Slice<?>을 리턴해 주도록 하여 불필요한 쿼리를 줄였습니다.
        
        ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4708ec9e-46c4-4330-bd97-bbf617a55761/Untitled.png)
        
        - FULL TEXT SEARCH를 위해 FULL TEXT INDEX를 적용하였고, MATCH~AGAINST를 사용하기 위해 Spring에서 MySQL의 함수를 사용할 수 있도록 설정해 주었습니다.