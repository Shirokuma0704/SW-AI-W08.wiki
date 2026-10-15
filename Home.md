# PintOS Project 2 위키 (KAIST 문서 정리)

KAIST Pintos 문서 중 **Project 2: User Programs**에 필요한 쪽만 한국어로 정리했어요 (｡•̀ᴗ-)✧
원문을 그대로 옮긴 번역이 아니라 **요약**이에요. 처음엔 여기서 감을 잡고, 중요한 건 원문에서 직접 확인하는 용도예요.

- 원문: https://casys-kaist.github.io/pintos-kaist/
- 정리한 날: 2026-10-15
- 문서 밖 내용(레포에서 직접 센 숫자 등)은 `> 덧붙임` 상자에 따로 적었어요. 원문 요약이랑 섞이지 않게요.
- Project 1 정리(00~09)는 [지난주 위키](https://github.com/Shirokuma0704/SW-AI-W07/wiki)에 있어요.

## Project 2 읽는 순서

Project2 Introduction이 "시작 전에 부록 Synchronization과 Virtual Address를 꼭 읽어라"라고 해서 Virtual Address를 개요 바로 뒤에 뒀어요. Synchronization은 Project 1 때 정리한 [03-부록-synchronization.md](https://github.com/Shirokuma0704/SW-AI-W07/wiki/03-부록-synchronization)를 그대로 보면 돼요. 나머지는 원문 왼쪽 목차 순서예요 (๑•̀ᴗ•́)و

| 파일 | 원문 쪽 | 한 줄 요약 |
|---|---|---|
| [10-프로젝트2-개요.md](10-프로젝트2-개요) | Project2 Introduction | 과제 규칙, 소스 파일 지도, 파일 시스템 한계, 디스크에 프로그램 넣기, 메모리 배치 |
| [11-부록-virtual-address.md](11-부록-virtual-address) | Appendix: Virtual Address | 주소 쪼개기 매크로, `KERN_BASE`, `is_user_vaddr`, `pml4_for_each` |
| [12-argument-passing.md](12-argument-passing) | Argument Passing | 호출 규약, `/bin/ls -l foo bar` 스택 그림, `process_exec()` 요구사항 |
| [13-user-memory.md](13-user-memory) | User Memory Access (+ 개요의 Accessing User Memory) | 막아야 할 포인터 4종, 원문이 말하는 두 방법, 자원 새는 문제 |
| [14-system-calls.md](14-system-calls) | System Calls | 레지스터 약속, 시스템 콜 14개, fork/exec/wait/open/write 자세히, 동기화 |
| [15-process-termination.md](15-process-termination) | Process Termination Message | `이름: exit(코드)` 한 줄, 찍지 않는 경우 |
| [16-deny-write.md](16-deny-write) | Deny Write on Executables | `file_deny_write()`, 실행 파일은 도는 동안 열어 두기 |
| [17-dup2-extra.md](17-dup2-extra) | Extend File Descriptor (Extra) | stdin/stdout 닫기, `dup2`, 켜는 법 |
| [18-FAQ2.md](18-FAQ2) | Project2 FAQ | 모범 답안 크기, 자주 막히는 증상, tid/pid |
| [19-테스트-지도2.md](19-테스트-지도2) | (레포 `tests/userprog` 등) | 테스트 95개, 배점, 각 테스트가 확인하는 것 |

## 숫자로 보는 Project 2

```
테스트          95개  = Project 2 77개 (userprog 63 + filesys 13 + multi-oom 1) + Project 1 18개
채점 비중        기능 40% · 견고성 30% · 파일 시스템 15% · multi-oom 10% · Project 1 5%
모범 답안 크기   파일 6개, +782 / -37 줄 (Extra 약 150줄 포함)
고칠 곳         userprog/process.c, userprog/syscall.c 가 대부분 (각각 +355, +429)
```

모범 답안 크기는 FAQ에 나와 있어요. 테스트 개수와 비중은 레포의 `userprog/Make.vars`, `tests/userprog/Grading.no-extra`, `Rubric.*` 파일을 직접 세서 적었어요 (10-15).
