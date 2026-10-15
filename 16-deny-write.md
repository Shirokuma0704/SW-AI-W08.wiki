# 16. Deny Write on Executables — 실행 중인 파일에 쓰기 막기

원문: [Deny Write on Executables](https://casys-kaist.github.io/pintos-kaist/project2/deny_write.html)
관련 테스트: `rox-simple`, `rox-child`, `rox-multichild` → [19-테스트-지도2.md](19-테스트-지도2)

## 할 일

**실행 파일로 쓰이고 있는 파일**에는 쓰기를 막아요 (・`ω´・)

- 왜냐하면: 디스크에서 바뀌는 중인 코드를 프로세스가 실행하면 무슨 일이 날지 몰라서, 많은 OS가 이렇게 해요.
- Project 3에서 가상 메모리를 만들면 특히 중요해지지만, 지금 해 둬도 손해는 없대요.

## 쓸 수 있는 함수

| 함수 | 하는 일 |
|---|---|
| `file_deny_write()` | 열린 파일에 쓰기를 막아요 |
| `file_allow_write()` | 다시 허용해요 (다른 곳에서 연 쪽이 막아 둔 게 아니라면요) |
| 파일 닫기 | 닫아도 쓰기가 다시 허용돼요 |

그래서 원문 결론: 프로세스 실행 파일에 쓰기를 막으려면, **프로세스가 도는 동안 그 파일을 계속 열어 둬야** 해요.
