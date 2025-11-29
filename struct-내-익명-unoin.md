### 익명 union 

page내에 union을 보면 이름이 없는 익명 union인걸 볼 수 있다.
```
struct page {
    //...
	union {
		struct uninit_page uninit;
		struct anon_page anon;
		struct file_page file;
	};
};
```

struct내 선언된 익명 union에는 아래와 같이 **바로 접근**할 수 있다.

```
page->uninit;
page->anon;
page->file;
```

**Union을 사용하는 이유:**
- 한 페이지는 동시에 하나의 타입만 가질 수 있음
- 메모리 절약: 4개 구조체 중 가장 큰 것의 크기만 차지
- `operations` 포인터가 현재 어떤 타입인지 결정 ([참고: Function Pointer in C](https://www.geeksforgeeks.org/c/function-pointer-in-c/))

```c
// operations 포인터로 현재 타입 확인
if (page->operations == &anon_ops) {
    // anon page 처리
    swap_in(page);
} else if (page->operations == &file_ops) {
    // file page 처리
    file_read(page);
}
```

### 페이지 타입
1. VM_UNINIT (Uninitialized)
: 아직 물리 메모리에 할당되지 않은 "약속" 상태의 페이지다. Page fault 발생 시 실제 타입(ANON/FILE)으로 전환된다

2. VM_ANON (Anonymous) 
: 파일과 연결되지 않은 메모리 페이지이다. 물리 메모리 부족 시 swap-out → swap disk로 이동하고. 다시 접근 시 swap-in → swap disk에서 복원

3. VM_FILE (File-backed) 
: 파일 시스템의 파일과 연결된 페이지다.
