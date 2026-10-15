# 15. Process Termination Message — 종료 메시지 찍기

원문: [Process Termination Message](https://casys-kaist.github.io/pintos-kaist/project2/process_termination.html)

## 할 일

사용자 프로세스가 끝날 때마다(`exit`를 불렀든, 다른 이유든) **프로세스 이름과 종료 코드**를 찍어요. 아래와 같은 모양이에요 (・ᴗ・)

```c
printf ("%s: exit(%d)\n", ...);
```

- 이름은 **`fork()`에 넘긴 전체 이름**이에요.
- 이런 때는 **찍지 않아요:**
  - 사용자 프로세스가 아닌 **커널 스레드**가 끝날 때
  - **`halt`** 시스템 콜로 꺼질 때
- 프로그램을 **올리지 못해서** 끝난 경우에는 찍어도 되고 안 찍어도 돼요.

## 다른 메시지는 찍지 마세요

- 원래 Pintos가 찍는 것 말고는 **아무것도 더 찍지 말래요.**
- 디버깅할 때 찍어 보는 건 좋지만, 그대로 두면 채점 스크립트가 헷갈려서 **점수가 깎여요.**

> 덧붙임: 테스트 기대 출력에서 이 줄을 직접 볼 수 있어요. 예를 들어 레포의 `tests/userprog/args-single.ck` 마지막 줄은 `args-single: exit(0)`이에요(10-15에 레포에서 읽음).
