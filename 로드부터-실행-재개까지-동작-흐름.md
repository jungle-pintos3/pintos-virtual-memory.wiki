```mermaid
sequenceDiagram
    participant CPU
    participant MMU
    participant PML4
    participant PFH as Page Fault Handler
    participant SPT
    participant PM as Physical Memory
    participant Disk as File/Disk
    
    Note over SPT,PM: Time 0: 프로그램 로드 (load_segment)
    SPT->>SPT: 0x400000 등록 (VM_FILE, frame=NULL)
    SPT->>SPT: 0x401000 등록 (VM_FILE, frame=NULL)
    SPT->>SPT: 0x402000 등록 (VM_FILE, frame=NULL)
    Note over PML4: PML4: [ ] 비어있음
    Note over PM: Physical: [ ] 할당 안됨
    
    Note over CPU,Disk: Time 1: 첫 명령어 실행 시도
    CPU->>MMU: 0x400000 접근
    MMU->>PML4: 0x400000 조회
    PML4-->>MMU: Entry 없음!
    MMU->>CPU: Page Fault Exception!
    
    Note over CPU,Disk: Time 2: Page Fault Handler
    CPU->>PFH: page_fault(0x400000)
    PFH->>SPT: spt_find_page(0x400000)
    SPT-->>PFH: Found! type=VM_FILE, frame=NULL
    
    PFH->>PM: palloc_get_page()
    PM-->>PFH: 할당 성공: 0x80000
    
    PFH->>Disk: file_read(0x80000)
    Disk-->>PFH: 데이터 로드 완료
    
    PFH->>PML4: pml4_set_page(0x400000, 0x80000)
    Note over PML4: PML4 Entry 생성!<br/>[0x400000→0x80000, P=1]
    PML4-->>PFH: 매핑 완료
    
    PFH->>SPT: page->frame = 0x80000 업데이트
    PFH-->>CPU: 재시도하세요
    
    Note over CPU,Disk: Time 3: 실행 재개
    CPU->>MMU: 0x400000 재접근
    MMU->>PML4: 0x400000 조회
    PML4-->>MMU: 0x80000 (Present=1)
    MMU->>PM: 0x80000 접근
    PM-->>CPU: 데이터 반환
    Note over CPU: 실행 성공! ✓
    
    Note over CPU,Disk: Time 4: 다음 페이지 접근
    CPU->>MMU: 0x401000 접근
    MMU->>PML4: 0x401000 조회
    PML4-->>MMU: Entry 없음!
    MMU->>CPU: Page Fault!
    Note over CPU,Disk: (Time 2와 동일한 과정 반복...)
```
