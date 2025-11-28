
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

struct내 선언된 익명 union에는 아래와 같이 바로 접근할 수 있다.

```
page->uninit;
page->anon;
page->file;
```