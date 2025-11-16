

## Architecture

```mermaid
graph TB
    subgraph "Entry Points"
        CLI["CLI Interface<br/>--url, --config, --plugin"]
        PKG["Python Package<br/>from s2nscanner import Scanner"]
    end
    
    subgraph "Core System"
        Scanner["Scanner Core<br/>- Configuration Manager<br/>- Execution Engine<br/>- Result Aggregator"]
        
        Config["Configuration Layer<br/>- CLI Args Parser<br/>- YAML Config Loader<br/>- Validation Engine"]
        
        Auth["Authentication Adapter<br/>- Basic Auth<br/>- Bearer Token<br/>- API Key<br/>- Custom Headers"]
        
        Logger["Logging System<br/>- Console Output<br/>- File Logging<br/>- Error Tracking"]
    end
    
    subgraph "Plugin System"
        PluginManager["Plugin Manager<br/>- Load Plugins<br/>- Validate Plugins<br/>- Execute Pipeline"]
        
        SQLPlugin["SQL Injection Plugin<br/>- Payload Generator<br/>- Response Analyzer"]
        
        XSSPlugin["XSS Plugin<br/>- Script Injection<br/>- DOM Analysis"]
        
        OtherPlugins["Other Plugins<br/>- CSRF<br/>- XXE<br/>- Path Traversal<br/>- Custom Plugins"]
    end
    
    subgraph "Network Layer"
        HTTPClient["HTTP Client<br/>- Request Builder<br/>- Connection Pool<br/>- Retry Logic"]
        
        RateLimiter["Rate Limiter<br/>- Request Throttling<br/>- Concurrent Control"]
        
        Crawler["Web Crawler<br/>- URL Discovery<br/>- Depth Control<br/>- Form Detection"]
    end
    
    subgraph "Analysis Engine"
        PayloadGen["Payload Generator<br/>- Context-aware<br/>- Mutation Engine"]
        
        ResponseAnalyzer["Response Analyzer<br/>- Pattern Matching<br/>- Behavioral Analysis<br/>- False Positive Filter"]
        
        VulnDetector["Vulnerability Detector<br/>- Risk Scoring<br/>- CVSS Calculator<br/>- Evidence Collector"]
    end
    
    subgraph "Error Handling"
        ErrorHandler["Error Handler<br/>- Exception Classifier<br/>- Retry Strategy<br/>- Graceful Degradation"]
        
        NetworkError["Network Error<br/>- Timeout<br/>- Connection Failed<br/>- DNS Error"]
        
        AuthError["Auth Error<br/>- Invalid Credentials<br/>- Token Expired<br/>- Permission Denied"]
        
        PluginError["Plugin Error<br/>- Load Failed<br/>- Execution Error<br/>- Invalid Config"]
    end
    
    subgraph "Reporting System"
        ReportGen["Report Generator<br/>- Data Formatter<br/>- Template Engine"]
        
        JSONOutput["JSON Output<br/>- Machine Readable<br/>- Full Details"]
        
        HTMLOutput["HTML Report<br/>- Interactive UI<br/>- Visual Dashboard"]
        
        ConsoleOutput["Console Output<br/>- Summary View<br/>- Verbose Mode"]
        
        CSVOutput["CSV Export<br/>- Data Analysis<br/>- Integration"]
    end
    
    subgraph "Storage & Cache"
        ResultStore["Result Storage<br/>- In-Memory Cache<br/>- Persistent Storage"]
        
        SessionManager["Session Manager<br/>- State Persistence<br/>- Resume Capability"]
    end
    
    %% Entry Point Connections
    CLI --> Config
    PKG --> Scanner
    
    %% Core System Connections
    Config --> Scanner
    Scanner --> Auth
    Scanner --> Logger
    Scanner --> PluginManager
    
    %% Plugin Connections
    PluginManager --> SQLPlugin
    PluginManager --> XSSPlugin
    PluginManager --> OtherPlugins
    
    %% Network Layer Connections
    Scanner --> HTTPClient
    Scanner --> Crawler
    HTTPClient --> RateLimiter
    Crawler --> HTTPClient
    
    %% Analysis Engine Connections
    PluginManager --> PayloadGen
    HTTPClient --> ResponseAnalyzer
    ResponseAnalyzer --> VulnDetector
    PayloadGen --> HTTPClient
    
    %% Error Handling Connections
    Scanner --> ErrorHandler
    HTTPClient --> NetworkError
    Auth --> AuthError
    PluginManager --> PluginError
    NetworkError --> ErrorHandler
    AuthError --> ErrorHandler
    PluginError --> ErrorHandler
    
    %% Reporting Connections
    VulnDetector --> ResultStore
    ResultStore --> ReportGen
    ReportGen --> JSONOutput
    ReportGen --> HTMLOutput
    ReportGen --> ConsoleOutput
    ReportGen --> CSVOutput
    
    %% Storage Connections
    Scanner --> SessionManager
    SessionManager --> ResultStore
    
    %% Styling
    classDef entryClass fill:#e3f2fd,stroke:#1976d2,stroke-width:3px, color: #000
    classDef coreClass fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px, color: #000
    classDef pluginClass fill:#fff3e0,stroke:#f57c00,stroke-width:2px, color: #000
    classDef networkClass fill:#e8f5e9,stroke:#388e3c,stroke-width:2px, color: #000
    classDef analysisClass fill:#fce4ec,stroke:#c2185b,stroke-width:2px, color: #000
    classDef errorClass fill:#ffebee,stroke:#d32f2f,stroke-width:2px, color: #000
    classDef reportClass fill:#e0f2f1,stroke:#00796b,stroke-width:2px, color: #000
    classDef storageClass fill:#f1f8e9,stroke:#689f38,stroke-width:2px, color: #000
    
    class CLI,PKG entryClass
    class Scanner,Config,Auth,Logger coreClass
    class PluginManager,SQLPlugin,XSSPlugin,OtherPlugins pluginClass
    class HTTPClient,RateLimiter,Crawler networkClass
    class PayloadGen,ResponseAnalyzer,VulnDetector analysisClass
    class ErrorHandler,NetworkError,AuthError,PluginError errorClass
    class ReportGen,JSONOutput,HTMLOutput,ConsoleOutput,CSVOutput reportClass
    class ResultStore,SessionManager storageClass
```


## 시스템 설계도

```mermaid
graph TB
    subgraph Entry["<b style='font-size:18px; color:#1565c0'>Entry Points (진입점)</b>"]
        CLI["CLI Interface<br/>명령줄 인터페이스<br/>--url, --config, --plugin"]
        PKG["Python Package<br/>파이썬 패키지<br/>from s2nscanner import Scanner"]
    end
    
    subgraph Core["<b style='font-size:18px; color:#6a1b9a'>Core System (핵심 시스템)</b>"]
        Scanner["Scanner Core<br/>스캐너 코어<br/>- 설정 관리자<br/>- 실행 엔진<br/>- 결과 집계기"]
        
        Config["Configuration Layer<br/>설정 레이어<br/>- CLI 인자 파서<br/>- YAML 설정 로더<br/>- 검증 엔진"]
        
        Auth["Authentication Adapter<br/>인증 어댑터<br/>- Basic Auth<br/>- Bearer Token<br/>- API Key<br/>- 커스텀 헤더"]
        
        Logger["Logging System<br/>로깅 시스템<br/>- 콘솔 출력<br/>- 파일 로깅<br/>- 오류 추적"]
    end
    
    subgraph Plugin["<b style='font-size:18px; color:#e65100'>Plugin System (플러그인 시스템)</b>"]
        PluginManager["Plugin Manager<br/>플러그인 관리자<br/>- 플러그인 로드<br/>- 플러그인 검증<br/>- 실행 파이프라인"]
        
        SQLPlugin["SQL Injection Plugin<br/>SQL 인젝션 플러그인<br/>- 페이로드 생성기<br/>- 응답 분석기"]
        
        XSSPlugin["XSS Plugin<br/>XSS 플러그인<br/>- 스크립트 인젝션<br/>- DOM 분석"]
        
        OtherPlugins["Other Plugins<br/>기타 플러그인<br/>- CSRF<br/>- XXE<br/>- Path Traversal<br/>- 커스텀 플러그인"]
    end
    
    subgraph Network["<b style='font-size:18px; color:#2e7d32'>Network Layer (네트워크 레이어)</b>"]
        HTTPClient["HTTP Client<br/>HTTP 클라이언트<br/>- 요청 빌더<br/>- 커넥션 풀<br/>- 재시도 로직"]
        
        RateLimiter["Rate Limiter<br/>속도 제한기<br/>- 요청 쓰로틀링<br/>- 동시성 제어"]
        
        Crawler["Web Crawler<br/>웹 크롤러<br/>- URL 탐색<br/>- 깊이 제어<br/>- 폼 감지"]
    end
    
    subgraph Analysis["<b style='font-size:18px; color:#ad1457'>Analysis Engine (분석 엔진)</b>"]
        PayloadGen["Payload Generator<br/>페이로드 생성기<br/>- 컨텍스트 인식<br/>- 변이 엔진"]
        
        ResponseAnalyzer["Response Analyzer<br/>응답 분석기<br/>- 패턴 매칭<br/>- 행동 분석<br/>- 오탐 필터"]
        
        VulnDetector["Vulnerability Detector<br/>취약점 탐지기<br/>- 위험도 점수화<br/>- CVSS 계산기<br/>- 증거 수집기"]
    end
    
    subgraph Error["<b style='font-size:18px; color:#c62828'>Error Handling (오류 처리)</b>"]
        ErrorHandler["Error Handler<br/>오류 핸들러<br/>- 예외 분류기<br/>- 재시도 전략<br/>- 우아한 성능 저하"]
        
        NetworkError["Network Error<br/>네트워크 오류<br/>- 타임아웃<br/>- 연결 실패<br/>- DNS 오류"]
        
        AuthError["Auth Error<br/>인증 오류<br/>- 잘못된 자격증명<br/>- 토큰 만료<br/>- 권한 거부"]
        
        PluginError["Plugin Error<br/>플러그인 오류<br/>- 로드 실패<br/>- 실행 오류<br/>- 잘못된 설정"]
    end
    
    subgraph Report["<b style='font-size:18px; color:#00695c'>Reporting System (보고 시스템)</b>"]
        ReportGen["Report Generator<br/>보고서 생성기<br/>- 데이터 포매터<br/>- 템플릿 엔진"]
        
        JSONOutput["JSON Output<br/>JSON 출력<br/>- 기계 판독 가능<br/>- 전체 세부정보"]
        
        HTMLOutput["HTML Report<br/>HTML 보고서<br/>- 인터랙티브 UI<br/>- 시각적 대시보드"]
        
        ConsoleOutput["Console Output<br/>콘솔 출력<br/>- 요약 뷰<br/>- 상세 모드"]
        
        CSVOutput["CSV Export<br/>CSV 내보내기<br/>- 데이터 분석<br/>- 통합"]
    end
    
    subgraph Storage["<b style='font-size:18px; color:#558b2f'>Storage & Cache (저장소 및 캐시)</b>"]
        ResultStore["Result Storage<br/>결과 저장소<br/>- 인메모리 캐시<br/>- 영구 저장소"]
        
        SessionManager["Session Manager<br/>세션 관리자<br/>- 상태 지속성<br/>- 재개 기능"]
    end
    
    %% Entry Point Connections
    CLI --> Config
    PKG --> Scanner
    
    %% Core System Connections
    Config --> Scanner
    Scanner --> Auth
    Scanner --> Logger
    Scanner --> PluginManager
    
    %% Plugin Connections
    PluginManager --> SQLPlugin
    PluginManager --> XSSPlugin
    PluginManager --> OtherPlugins
    
    %% Network Layer Connections
    Scanner --> HTTPClient
    Scanner --> Crawler
    HTTPClient --> RateLimiter
    Crawler --> HTTPClient
    
    %% Analysis Engine Connections
    PluginManager --> PayloadGen
    HTTPClient --> ResponseAnalyzer
    ResponseAnalyzer --> VulnDetector
    PayloadGen --> HTTPClient
    
    %% Error Handling Connections
    Scanner --> ErrorHandler
    HTTPClient --> NetworkError
    Auth --> AuthError
    PluginManager --> PluginError
    NetworkError --> ErrorHandler
    AuthError --> ErrorHandler
    PluginError --> ErrorHandler
    
    %% Reporting Connections
    VulnDetector --> ResultStore
    ResultStore --> ReportGen
    ReportGen --> JSONOutput
    ReportGen --> HTMLOutput
    ReportGen --> ConsoleOutput
    ReportGen --> CSVOutput
    
    %% Storage Connections
    Scanner --> SessionManager
    SessionManager --> ResultStore
    
    %% Styling
    classDef entryClass fill:#e3f2fd,stroke:#1565c0,stroke-width:3px, color: #000
    classDef coreClass fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px, color: #000
    classDef pluginClass fill:#fff3e0,stroke:#e65100,stroke-width:2px, color: #000
    classDef networkClass fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px, color: #000
    classDef analysisClass fill:#fce4ec,stroke:#ad1457,stroke-width:2px, color: #000
    classDef errorClass fill:#ffebee,stroke:#c62828,stroke-width:2px, color: #000
    classDef reportClass fill:#e0f2f1,stroke:#00695c,stroke-width:2px, color: #000
    classDef storageClass fill:#f1f8e9,stroke:#558b2f,stroke-width:2px, color: #000
    
    class CLI,PKG entryClass
    class Scanner,Config,Auth,Logger coreClass
    class PluginManager,SQLPlugin,XSSPlugin,OtherPlugins pluginClass
    class HTTPClient,RateLimiter,Crawler networkClass
    class PayloadGen,ResponseAnalyzer,VulnDetector analysisClass
    class ErrorHandler,NetworkError,AuthError,PluginError errorClass
    class ReportGen,JSONOutput,HTMLOutput,ConsoleOutput,CSVOutput reportClass
    class ResultStore,SessionManager storageClass
```