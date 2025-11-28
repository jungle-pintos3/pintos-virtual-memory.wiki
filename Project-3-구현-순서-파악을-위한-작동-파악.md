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


```mermaid
graph TB
    subgraph "Time 0: load_segment 직후"
        S0_SPT["SPT<br/>0x400000: frame=NULL, type=VM_FILE<br/>0x401000: frame=NULL, type=VM_FILE<br/>0x402000: frame=NULL, type=VM_FILE"]
        S0_PML4["PML4<br/>(empty)"]
        S0_PM["Physical Memory<br/>(empty)"]
        
        S0_SPT -.->|"아직 매핑 없음"| S0_PML4
    end
    
    subgraph "Time 2: Page Fault Handler 종료 후"
        S2_SPT["SPT<br/>0x400000: frame=0x80000, type=VM_FILE<br/>0x401000: frame=NULL, type=VM_FILE<br/>0x402000: frame=NULL, type=VM_FILE"]
        S2_PML4["PML4<br/>0x400000 → 0x80000 (P=1)"]
        S2_PM["Physical Memory<br/>0x80000: [code data]"]
        
        S2_SPT -->|"매핑 생성!"| S2_PML4
        S2_PML4 -->|"참조"| S2_PM
    end
    
    subgraph "Time 4: 두 번째 페이지도 로드 후"
        S4_SPT["SPT<br/>0x400000: frame=0x80000<br/>0x401000: frame=0x81000<br/>0x402000: frame=NULL"]
        S4_PML4["PML4<br/>0x400000 → 0x80000 (P=1)<br/>0x401000 → 0x81000 (P=1)"]
        S4_PM["Physical Memory<br/>0x80000: [code data]<br/>0x81000: [code data]"]
        
        S4_SPT --> S4_PML4
        S4_PML4 --> S4_PM
    end
    
    style S0_PML4 fill:#f44336,color:#fff
    style S0_PM fill:#f44336,color:#fff
    style S2_PML4 fill:#ff9800
    style S2_PM fill:#ff9800
    style S4_PML4 fill:#4caf50,color:#fff
    style S4_PM fill:#4caf50,color:#fff
```

```mermaid
graph TB
    subgraph "Project 2: Eager Loading"
        A1[load_segment 호출]
        A2[Physical Memory 즉시 할당<br/>palloc_get_page]
        A3[File Read<br/>file_read]
        A4[PML4 매핑<br/>install_page]
        A5[User Virtual 0x400000 → Physical 0x80000]
        
        A1 --> A2 --> A3 --> A4 --> A5
    end
    
    subgraph "Project 3: Lazy Loading"
        B1[load_segment 호출]
        B2[Physical Memory 할당 X<br/>SPT에만 등록]
        B3[vm_alloc_page_with_initializer]
        B4[SPT Entry 생성<br/>type: VM_FILE, aux: file info]
        B5[PML4에 매핑 없음!]
        
        B1 --> B2 --> B3 --> B4 --> B5
    end