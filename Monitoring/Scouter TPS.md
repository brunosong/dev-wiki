---
tags:
  - Scouter
---

# Scouter TPS

## TPS

Transaction Per Second(TPS)는 1초에 서버가 처리할 수 있는 트랜잭션의 양입니다.

- TPS는 초당 트랜잭션의 개수를 말합니다.
- TPS는 서비스 성능의 기준이 됩니다.
- 평소에 TPS 지표를 확인해야 합니다. 무슨 요일, 몇 시에 최대치가 되는지 알아야 합니다.
- TPS가 더 이상 올라가지 않는 지점을 Saturation Point라고 합니다.
- Saturation Point를 넘어서 사용자가 몰리면 TPS가 고정된 상태에서 응답시간이 길어집니다.

### 학습정보 API

(그래프 설명) 파드별 TPS 선 수십 개가 겹쳐 있는 Scouter 차트입니다. 세로축은 0~200입니다. 저녁 무렵 트래픽이 몰리는 구간에서 대부분 파드가 60~80 사이에 모여 있고, 툴팁 하나를 찍어 보면 `Time : 19:35, Value : 86.78`입니다.

- 파드 하나당 TPS는 평균 80 정도입니다.

### Recent User

(그래프 설명) 하루 동안의 Recent User 차트입니다. 세로축은 0~10K입니다. 낮에 1.5K 정도로 한 번 솟고, 저녁에 천천히 올라가 6K를 조금 넘는 곳에서 정점을 찍은 뒤 빠르게 떨어집니다.

측정에 대한 설명은 아래 문서에 있습니다.

[scouter/scouter.document/tech/Why-Recent-User_kr.md at master · scouter-project/scouter](https://github.com/scouter-project/scouter/blob/master/scouter.document/tech/Why-Recent-User_kr.md)

- 5분 동안 요청한 사용자를 묶어서 보여 줍니다.
- 하지만 학습정보 API의 Recent User는 10개 이하로 표시되지 않습니다. 이유가 무엇일까요?
    - 스카우터가 Recent User를 수집할 때 쓰는 소스입니다.

        ```java
        @ConfigDesc("User ID based(0 : Remote Address, 1 : Cookie(JSESSIONID), 2 : Cookie(SCOUTER), 3 : Header) \n - able to set value for 1.Cookie and 3.Header \n - refer to 'trace_user_session_key'")
        public int trace_user_mode = 2;
        
        //유니크한 사용자 판별을 위해 랜덤 더미 숫자를 만들어 쿠키를 사용하고 있습니다. 
        //사용자 판별 방식을 바꾸시려면 trace_user_mode 설정을 바꾸시면 됩니다.
        ```

    - 2번이 기본값으로 쓰이고 있습니다.
    - ALB를 거치면서 IP가 바뀌는 등 여러 요인의 영향으로 보입니다.
- 결론만 보면 스카우터 쿠키값이 정상적으로 동작하지 않고 있다고 봐야 할 것 같습니다.
- 이 글의 중요한 포인트는 아니니 나중에 정리하겠습니다.

### Service Count

(그래프 설명) 파드별 Service Count 차트입니다. 세로축은 0~50K입니다. 모양은 TPS 차트와 같고, 같은 파드의 같은 시각(`19:35`) 값이 `26,034`입니다.

- 이 부분이 가장 궁금했습니다.
- Service Count는 분당 처리 건수를 보여 줍니다. (cnt/min)

Q : 한 파드가 초당 80TPS를 소화하고 있는데 한 파드의 Service Count는 27000 정도입니다. 80 곱하기 60을 해도 4800건인데 27000이 나왔다는 건 어떻게 봐야 할까요?

A : 스카우터 오류인지는 확실하지 않지만, Daily로 Service Count를 보면 1분이 아니라 5분 기준이라고 볼 수 있습니다. (27000 / 5) / 60이 되는 것입니다. 만약 한 파드가 1분에 4800개의 요청을 받는데 특정 시점에 TPS가 100에서 멈춘다면, 1초에 100개만 처리되고 나머지 4700개는 대기해야 하니 큰일 나는 상황입니다.
