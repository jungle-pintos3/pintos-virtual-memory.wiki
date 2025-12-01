- 하나의 ELF파일에는 여러 개의 program header가 있다
- program header는 세그먼트마다 하나씩 존재한다
> 참고) 세그먼트란?
>  동일한 메모리 속성(read-only, writable, ...)을 가진 하나 또는 그 이상의 섹션의 집합

```
hello.c (파일 1개)
  ↓ 컴파일
hello (ELF 파일 1개)
  ├─ ELF Header (1개)
  ├─ Program Header Table
  │   ├─ Program Header #0 (PHDR)
  │   ├─ Program Header #1 (INTERP)
  │   ├─ Program Header #2 (LOAD - 읽기 전용)  ← phdr 구조체
  │   ├─ Program Header #3 (LOAD - 코드)       ← phdr 구조체
  │   ├─ Program Header #4 (LOAD - 상수)       ← phdr 구조체
  │   ├─ Program Header #5 (LOAD - 데이터)     ← phdr 구조체
  │   └─ ...
  └─ 실제 데이터 (코드, 데이터, ...)
```

**phdr 구조체**
```
struct Phdr {
    uint32_t p_type;    // PT_LOAD인지만 알려줌
    uint32_t p_flags;   // R/W/E 권한만 알려줌
    uint64_t p_offset;  // 파일 위치
    uint64_t p_vaddr;   // 메모리 주소
    uint64_t p_filesz;  // 파일 크기
    uint64_t p_memsz;   // 메모리 크기
    uint64_t p_align;   // 정렬
};
```

메모리 영역 구분

영역 | 판별 방법 | Program Header
-- | -- | --
코드 (.text) | p_flags = R+E | PT_LOAD #3
상수 (.rodata) | p_flags = R | PT_LOAD #4
데이터 (.data) | p_flags = RW, filesz > 0 | PT_LOAD #5
.bss | p_flags = RW, memsz > filesz | PT_LOAD #5
스택 | ❌ Program Header 없음! | setup_stack()에서 별도 생성

<br class="Apple-interchange-newline">