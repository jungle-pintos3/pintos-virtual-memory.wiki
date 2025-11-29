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
1. VM_UNINIT
: 페이지는 할당되어 해당하는 struct page는 존재하지만, 아직 물리프레임이 할당되지 않았으며 실제 페이지 내용이 로드되지 않은 상태. 사용자가 해당 페이지에 접근하려고 시도하여 **page fault**가 발생하면, 커널은 `vm_try_handle_fault`를 통해 `uninit_initialize`함수를 호출하여 페이지를 초기화한다. Page fault 발생 시 실제 타입(ANON/FILE)으로 전환된다

2. VM_ANON 
: 파일과 연결되지 않은 메모리 페이지이다. 실행 파일 내에서 사용하는 스택, 힙과 같은 메모리. 

3. VM_FILE (File-backed) 
: 파일 시스템의 파일과 연결된 페이지다.
