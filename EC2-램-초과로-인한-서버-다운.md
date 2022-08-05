### 문제상황
- EC2(Ubuntu) t2.micro → 1 Core, Ram 1Gb
- 빌드 자동화와 무중단 배포를 위해 서버를 2대 운영하는 상황에서 깃 허브에서 푸쉬했을 때, 서버 메모리의 부하로 인해 CPU 100% 까지 올라가는 상황이었습니다.
- 이로 인해 API를 호출했을 때, 연결을 못해 Time Out이 발생하는 상황과 SSH로 접근도 불가능한 상황이었습니다.
<img width="1233" alt="CPU" src="https://user-images.githubusercontent.com/39722357/182999265-5775ad79-9b7f-43ba-bf1f-4e2ec787c8a5.png">
    
<img width="721" alt="kswapd0_CPU99_스왑 메모리 (1)" src="https://user-images.githubusercontent.com/39722357/182999274-aa992575-047a-43ee-b46b-1647f1cd6b17.png">

    
### 해결방안
- 리눅스 스와핑을 통한 가상메모리 생성 및 사용
- 리눅스는 하드디스크를 가상 메모리로 전환시켜 사용할 수 있다는 것을 확인
- AWS 권장사양에 따라 RAM이 2GB이하 일 때 권장 스왑 공간은 RAM 용량의 2배인 2GB로 선정
- 스왑 파일 생성 및 권한을 주어 실행하여 기존 RAM 초과 시 스와핑을 통해 추가 RAM 사용

#### 스와핑 전

<img width="584" alt="EC2-프리티어-초기 메모리" src="https://user-images.githubusercontent.com/39722357/182999432-3918bd2d-dd2a-490e-a550-48d11387847b.png">
<br/>

#### 스와핑 후


<img width="581" alt="EC2-프리티어-스왑후" src="https://user-images.githubusercontent.com/39722357/182999438-505756d6-f1d0-4df5-aa44-9d89c0a40701.png">
            

        
#### 인스턴스 유형 업그레이드       
- t3a.medium ( AMD CPU, 2Core, Ram 4Gb ) 
        
### 의견 결정
- 하드디스크를 가상메모리로 사용해도 웹 소켓 통신, 스케줄러, Redis를 EC2 환경에 구성해서 사용한다고 하면, 메모리를 더 사용할 것으로 예상되었다.
- 결론, 인스턴스 유형을 업그레이드 하는 방향으로 결정하게되었다.