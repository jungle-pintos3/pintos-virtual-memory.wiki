> 😃 "aux 이거 뭐입니까? spt면 spt, file이면 file 을 넘기면 서로 편하지 아늘까요?"

> 🤓 그러면 전달하고자 하는 정보의 종류마다 함수를 만들어줘야 됩니다. 번거롭겠지요?  <Br/>
>   범용 함수를 쓰면 좋겠지요? 그래서 aux를 씁니다. 이 설계 패턴을 Context Passing 이라고 하지욥.

## Context Passing

**일반적인 패턴**
```c
callback_함수(데이터, void *context);
             ↑       ↑
           처리할 것  추가 정보
```

C 언어에서 자주 사용합니다.
- qsort(arr, len, size, compare_func, void *context)
- pthread_create(thread, NULL, thread_func, void *arg)
- signal(SIGINT, handler, void *context)

### 📚 aux의 다양한 이름들
같은 개념(함수에 추가로 전달할 정보), 다른 이름
이름 | 사용처 | 의미
-- | -- | --
aux | Pintos | Auxiliary data
context | 일반적 | 문맥 정보
arg | pthread | Argument
userdata | GUI 프레임워크 | 사용자 데이터
closure | 함수형 언어 | 캡처된 변수



