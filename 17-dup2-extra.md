# 17. Extend File Descriptor (Extra) — stdin/stdout 닫기와 `dup2`

원문: [Extend File Descriptor (Extra)](https://casys-kaist.github.io/pintos-kaist/project2/dup.html)

**선택 과제**예요. 테스트를 **전부 통과해야만** 점수를 줘요(전부 아니면 0) ( ˘•ω•˘ )

## 할 일 두 개

### 1. stdin, stdout도 닫을 수 있게

- 지금 Pintos는 `stdin`, `stdout`의 fd를 닫는 걸 막아 둬요.
- 리눅스처럼 닫을 수 있게 바꿔요.
  - `stdin`을 닫았으면 그 프로세스는 **입력을 절대 읽지 않아야** 해요.
  - `stdout`을 닫았으면 **아무것도 출력하지 않아야** 해요.

### 2. `dup2` 시스템 콜

```c
int dup2 (int oldfd, int newfd);
```

- `oldfd`의 복사본을 **`newfd` 번호로** 만들고, 성공하면 `newfd`를 돌려줘요.
- `newfd`가 이미 열려 있었으면 **조용히 닫고** 다시 써요.
- `oldfd`가 유효하지 않으면 실패(`-1`)하고, **`newfd`는 닫지 않아요.**
- `oldfd`가 유효하고 `newfd`와 같은 값이면 **아무것도 안 하고** `newfd`를 돌려줘요.
- 성공한 뒤에는 두 fd를 바꿔 써도 돼요. **서로 다른 fd지만 같은 "열린 파일"을 가리켜서**, 파일 위치(offset)와 상태 플래그를 공유해요. 한쪽에서 `seek`하면 다른 쪽 위치도 바뀌어요.
- `dup`한 fd의 이 성질은 **`fork` 뒤에도 유지**돼야 해요.

## 켜는 법

원문: Extra를 제출하거나 돌리려면 `userprog/Make.vars`를 고쳐야 해요 → [10-프로젝트2-개요.md](10-프로젝트2-개요)

> 덧붙임 (레포에서 읽음, 10-15): `userprog/Make.vars` 9~12번째 줄에 주석 처리된 세 줄이 있어요. `TDEFINE := -DEXTRA2`, `TEST_SUBDIRS += tests/userprog/dup2`, `GRADING_FILE = .../Grading.extra`. 주석을 풀면 Extra 테스트가 들어가요.
>
> - 테스트는 `dup2-simple`(1점), `dup2-complex`(3점) 두 개예요(`tests/userprog/dup2/Rubric`).
> - `Grading.extra`에서는 Extra 묶음이 **20%**를 차지해요. 나머지 비중은 기본 채점과 같아요.
> - 테스트 파일 맨 위 주석이 각각 "This is just for fun."과 "This is the final boss of Pintos Project 2."예요 (￣▽￣;)
> - 원문 FAQ에 따르면 모범 답안 중 약 150줄이 Extra 관련이에요 → [18-FAQ2.md](18-FAQ2)
