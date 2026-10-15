# 11. 부록 — Virtual Address

원문: [Virtual Addresses](https://casys-kaist.github.io/pintos-kaist/appendix/virtual_address.html)

Project 2 개요가 **시작 전에 읽으라고** 콕 집은 부록이에요 (๑•̀ㅂ•́)و✧
가상 주소를 쪼개 보는 매크로와, 사용자/커널 영역을 가르는 매크로가 모여 있어요.

## 64비트 가상 주소 구조

```
63      48 47     39 38     30 29     21 20     12 11      0
 부호 확장 | PML4    | PDPT    | PD      | PT      | 페이지 안
          | 9비트    | 9비트    | 9비트    | 9비트    | 오프셋 12비트
```

- 페이지 테이블이 **4단계**예요. 9비트씩 4번 들어가고, 마지막 12비트가 페이지 안 위치예요.
- 12비트 = 4,096 = 페이지 하나 크기예요.

## 주소를 쪼개는 매크로 (`include/threads/vaddr.h`, `include/threads/mmu.h`)

| 이름 | 뜻 |
|---|---|
| `PGSHIFT`, `PGBITS` | 오프셋 부분의 시작 비트(0)와 비트 수(12) |
| `PGMASK` | 오프셋 비트만 1인 마스크 (`0xfff`) |
| `PGSIZE` | 페이지 크기 (4,096 바이트) |
| `pg_ofs(va)` | 주소에서 **페이지 안 오프셋**만 꺼내요 |
| `pg_no(va)` | 주소에서 **페이지 번호**만 꺼내요 |
| `pg_round_down(va)` | `va`가 들어 있는 **페이지의 시작 주소** (오프셋을 0으로) |
| `pg_round_up(va)` | 가장 가까운 **다음 페이지 경계**로 올림 |

## 사용자 / 커널 경계

| 이름 | 뜻 |
|---|---|
| `KERN_BASE` | 커널 영역의 시작. 기본값 `0x8004000000`. 0 ~ `KERN_BASE`가 사용자 영역이에요 |
| `is_user_vaddr(va)` | 사용자 영역 주소면 참 |
| `is_kernel_vaddr(va)` | 커널 영역 주소면 참 |

## 물리 주소 ↔ 커널 가상 주소

x86-64에는 물리 주소로 메모리를 바로 읽는 방법이 없어요. 그래서 Pintos는 커널 영역을 물리 메모리와 **1:1로** 매핑해 둬요.
`KERN_BASE` + 물리 주소 = 그 물리 주소를 가리키는 커널 가상 주소예요.

| 이름 | 뜻 |
|---|---|
| `ptov(paddr)` | 물리 주소 → 커널 가상 주소 |
| `vtop(vaddr)` | 커널 가상 주소 → 물리 주소 (커널 주소만 넣어야 해요) |

## 페이지 테이블 엔트리(PTE)를 다루는 것 (`include/threads/mmu.h`)

| 이름 | 뜻 |
|---|---|
| `is_user_pte(pte)`, `is_kern_pte(pte)` | 이 PTE가 사용자 것인지 / 커널 것인지 |
| `is_writable(pte)` | 이 PTE가 가리키는 주소에 쓸 수 있는지 |
| `pml4_for_each(pml4, func, aux)` | PML4 아래 **유효한 엔트리마다** `func`를 불러요. `func`가 거짓을 돌려주면 멈추고 거짓을 돌려줘요 |

`func`의 모양은 이래요.

```c
typedef bool pte_for_each_func (uint64_t *pte, void *va, void *aux);
```

원문에는 사용자 페이지와 쓰기 가능한 페이지를 찍어 보는 짧은 예시 함수가 있어요.

> 덧붙임: `pml4_for_each()`는 [14-system-calls.md](14-system-calls)의 `fork` 설명에 다시 나와요. 원문이 "템플릿이 이 함수로 사용자 메모리 전체를 복사하니, 넘겨주는 함수의 빠진 부분을 채우라"고 해요.
