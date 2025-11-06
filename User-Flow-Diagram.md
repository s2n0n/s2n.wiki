Welcome to the s2n wiki
- This document describes a user flow of `s2n`
- Korean Version is also available below
- 하단에 한국어 버전 그래프가 있습니다 [바로가기](#유저-플로우-그래프-kr)

# User Flow

## Graph (EN)

```mermaid
graph TD
    Start["S2N Scanner"] --> Entry{Entry Point}
    
    %% CLI Flow
    Entry -->|CLI| CLI_Start["CLI Interface"]
    CLI_Start --> CLI_Input{Input Method}
    CLI_Input -->|Command Args| CLI_Args["Parse CLI Arguments<br/>--url, --plugin, --auth, etc."]
    CLI_Input -->|Config File| CLI_Config["Load YAML Config<br/>--config config.yaml"]
    
    CLI_Args --> CLI_Validate["Validate Input"]
    CLI_Config --> CLI_Validate
    
    CLI_Validate -->|Valid| CLI_Setup["Setup Scanner<br/>- Logger<br/>- Auth Adapter<br/>- Plugins"]
    CLI_Validate -->|Invalid| CLI_Error["CLI Error Handler<br/>Show Usage & Exit"]
    
    CLI_Setup --> CLI_Execute["Execute Scan"]
    CLI_Execute --> CLI_Try{Try Execute}
    CLI_Try -->|Success| Report
    CLI_Try -->|NetworkError| CLI_Net_Error["Handle Network Error<br/>Retry or Exit"]
    CLI_Try -->|AuthError| CLI_Auth_Error["Handle Auth Error<br/>Check Credentials"]
    CLI_Try -->|PluginError| CLI_Plugin_Error["Handle Plugin Error<br/>Skip or Exit"]
    CLI_Try -->|OtherError| CLI_Other_Error["Handle Unexpected Error<br/>Log & Exit"]
    
    CLI_Net_Error --> CLI_Retry{Retry?}
    CLI_Retry -->|Yes| CLI_Execute
    CLI_Retry -->|No| End_Error["Exit with Error Code"]
    CLI_Auth_Error --> End_Error
    CLI_Plugin_Error --> End_Error
    CLI_Other_Error --> End_Error
    
    %% Package Flow
    Entry -->|Package| PKG_Start["Python Import"]
    PKG_Start --> PKG_Import{Import Type}
    PKG_Import -->|Full Scanner| PKG_Scanner["from s2nscanner import Scanner"]
    PKG_Import -->|Specific Plugin| PKG_Plugin["from s2nscanner.plugins import sql, xss"]
    PKG_Import -->|Quick Scan| PKG_Quick["from s2nscanner import quick_scan"]
    
    PKG_Scanner --> PKG_Init["Initialize Scanner<br/>Scanner(url, config, plugins)"]
    PKG_Plugin --> PKG_Plugin_Init["Initialize Plugin<br/>Configure specific scanner"]
    PKG_Quick --> PKG_Quick_Init["quick_scan(url, plugins)"]
    
    PKG_Init --> PKG_Config["Configure Options<br/>- Set timeout<br/>- Set depth<br/>- Set auth"]
    PKG_Plugin_Init --> PKG_Config
    PKG_Quick_Init --> PKG_Execute["Execute Scan"]
    
    PKG_Config --> PKG_Execute
    PKG_Execute --> PKG_Try{Try Execute}
    PKG_Try -->|Success| Report
    PKG_Try -->|S2NException| PKG_S2N_Error["Catch S2NException<br/>Handle gracefully"]
    PKG_Try -->|Exception| PKG_Gen_Error["Catch General Exception<br/>User handles"]
    
    PKG_S2N_Error --> PKG_Error_Handle["Error Handling<br/>- Log error<br/>- Return error dict<br/>- Raise if needed"]
    PKG_Gen_Error --> PKG_Error_Handle
    PKG_Error_Handle --> End_Error
    
    %% Report Flow
    Report["Generate Report"] --> Report_Format{Output Format}
    Report_Format -->|JSON File| Report_JSON["Save JSON<br/>results.json"]
    Report_Format -->|Console Short| Report_Short["Print Summary<br/>Vulnerability count"]
    Report_Format -->|Console Verbose| Report_Verbose["Print Detailed<br/>Full findings"]
    Report_Format -->|HTML Report| Report_HTML["Generate HTML<br/>report.html"]
    Report_Format -->|CSV Export| Report_CSV["Export CSV<br/>results.csv"]
    
    Report_JSON --> Report_Success["Report Success"]
    Report_Short --> Report_Success
    Report_Verbose --> Report_Success
    Report_HTML --> Report_Success
    Report_CSV --> Report_Success
    
    Report_Success --> Exit_Check{Vulnerabilities Found?}
    Exit_Check -->|Yes| End_Vuln["Exit Code 1<br/>Vulnerabilities Detected"]
    Exit_Check -->|No| End_Clean["Exit Code 0<br/>No Vulnerabilities"]
    
    %% Styling
    classDef errorClass fill:#ff6b6b,stroke:#c92a2a,color:#fff
    classDef successClass fill:#51cf66,stroke:#2f9e44,color:#fff
    classDef processClass fill:#4dabf7,stroke:#1971c2,color:#fff
    classDef decisionClass fill:#ffd43b,stroke:#fab005,color:#000
    
    class CLI_Error,CLI_Net_Error,CLI_Auth_Error,CLI_Plugin_Error,CLI_Other_Error,PKG_S2N_Error,PKG_Gen_Error,PKG_Error_Handle,End_Error,End_Vuln errorClass
    class Report_Success,End_Clean successClass
    class CLI_Setup,CLI_Execute,PKG_Init,PKG_Execute,Report processClass
    class Entry,CLI_Input,CLI_Try,PKG_Import,PKG_Try,Report_Format,Exit_Check,CLI_Retry decisionClass
```

## 유저 플로우 그래프 (KR)

```mermaid
graph TD
    Start["S2N Scanner<br/>웹 애플리케이션 보안 스캐너"] --> Entry{Entry Point<br/>진입점 선택}
    
    %% ============================================
    %% CLI Flow
    %% ============================================
    Entry -->|"CLI<br/>(터미널 명령어)"| CLI_Start["CLI Interface<br/>명령줄 인터페이스"]
    CLI_Start --> CLI_Input{"Input Method<br/>입력 방식 선택"}
    
    CLI_Input -->|"Command Args<br/>(직접 입력)"| CLI_Args["Parse CLI Arguments<br/>CLI 인자 파싱<br/>--url, --plugin, --auth 등"]
    CLI_Input -->|"Config File<br/>(설정 파일)"| CLI_Config["Load YAML Config<br/>YAML 설정 로드<br/>--config config.yaml"]
    
    CLI_Args --> CLI_Validate["Validate Input<br/>입력값 검증"]
    CLI_Config --> CLI_Validate
    
    CLI_Validate -->|"Valid<br/>(유효함)"| CLI_Setup["Setup Scanner<br/>스캐너 초기화<br/>- Logger 설정<br/>- Auth Adapter 구성<br/>- Plugins 로드"]
    CLI_Validate -->|"Invalid<br/>(유효하지 않음)"| CLI_Error["CLI Error Handler<br/>에러 처리<br/>사용법 출력 후 종료"]
    
    CLI_Setup --> CLI_Execute["Execute Scan<br/>스캔 실행"]
    CLI_Execute --> CLI_Try{"Try Execute<br/>실행 시도"}
    
    CLI_Try -->|"Success<br/>(성공)"| Report
    CLI_Try -->|"NetworkError<br/>(네트워크 오류)"| CLI_Net_Error["Handle Network Error<br/>네트워크 에러 처리<br/>재시도 또는 종료"]
    CLI_Try -->|"AuthError<br/>(인증 실패)"| CLI_Auth_Error["Handle Auth Error<br/>인증 에러 처리<br/>자격증명 확인 필요"]
    CLI_Try -->|"PluginError<br/>(플러그인 오류)"| CLI_Plugin_Error["Handle Plugin Error<br/>플러그인 에러 처리<br/>건너뛰기 또는 종료"]
    CLI_Try -->|"OtherError<br/>(기타 오류)"| CLI_Other_Error["Handle Unexpected Error<br/>예상치 못한 에러<br/>로그 기록 후 종료"]
    
    CLI_Net_Error --> CLI_Retry{"Retry?<br/>재시도할까요?<br/>(max_retries 설정)"}
    CLI_Retry -->|"Yes<br/>(예)"| CLI_Execute
    CLI_Retry -->|"No<br/>(아니오)"| End_Error["Exit with Error Code<br/>에러 코드로 종료<br/>exit(1)"]
    CLI_Auth_Error --> End_Error
    CLI_Plugin_Error --> End_Error
    CLI_Other_Error --> End_Error
    
    %% ============================================
    %% Package Flow
    %% ============================================
    Entry -->|"Package<br/>(Python 라이브러리)"| PKG_Start["Python Import<br/>파이썬 모듈 임포트"]
    PKG_Start --> PKG_Import{"Import Type<br/>임포트 방식"}
    
    PKG_Import -->|"Full Scanner<br/>(전체 스캐너)<br/>가장 유연한 제어"| PKG_Scanner["from s2nscanner import Scanner<br/>Scanner 클래스 임포트"]
    PKG_Import -->|"Specific Plugin<br/>(특정 플러그인)<br/>필요한 것만 사용"| PKG_Plugin["from s2nscanner.plugins<br/>import sql, xss<br/>플러그인별 임포트"]
    PKG_Import -->|"Quick Scan<br/>(빠른 실행)<br/>간편한 헬퍼 함수"| PKG_Quick["from s2nscanner<br/>import quick_scan<br/>원라인 스캔"]
    
    PKG_Scanner --> PKG_Init["Initialize Scanner<br/>스캐너 초기화<br/>Scanner(url, config, plugins)"]
    PKG_Plugin --> PKG_Plugin_Init["Initialize Plugin<br/>플러그인 초기화<br/>개별 스캐너 설정"]
    PKG_Quick --> PKG_Quick_Init["quick_scan(url, plugins)<br/>빠른 스캔 실행<br/>최소 설정으로 바로 실행"]
    
    PKG_Init --> PKG_Config["Configure Options<br/>옵션 설정<br/>- Set timeout (타임아웃)<br/>- Set depth (크롤링 깊이)<br/>- Set auth (인증)"]
    PKG_Plugin_Init --> PKG_Config
    PKG_Quick_Init --> PKG_Execute["Execute Scan<br/>스캔 실행"]
    
    PKG_Config --> PKG_Execute
    PKG_Execute --> PKG_Try{"Try Execute<br/>실행 시도"}
    
    PKG_Try -->|"Success<br/>(성공)"| Report
    PKG_Try -->|"S2NException<br/>(정의된 예외)<br/>처리 가능"| PKG_S2N_Error["Catch S2NException<br/>S2N 예외 포착<br/>우아한 에러 처리"]
    PKG_Try -->|"Exception<br/>(일반 예외)<br/>사용자 책임"| PKG_Gen_Error["Catch General Exception<br/>일반 예외 포착<br/>사용자가 처리"]
    
    PKG_S2N_Error --> PKG_Error_Handle["Error Handling<br/>에러 처리 옵션<br/>- Log error (로그 기록)<br/>- Return error dict (에러 딕셔너리 반환)<br/>- Raise if needed (필요시 재발생)"]
    PKG_Gen_Error --> PKG_Error_Handle
    PKG_Error_Handle --> End_Error
    
    %% ============================================
    %% Report Flow (합류점)
    %% ============================================
    Report["Generate Report<br/>리포트 생성<br/>CLI와 Package 합류 지점"] --> Report_Format{"Output Format<br/>출력 형식 선택"}
    
    Report_Format -->|"JSON File<br/>(JSON 파일)<br/>기계 판독용, API 연동"| Report_JSON["Save JSON<br/>JSON 저장<br/>results.json"]
    Report_Format -->|"Console Short<br/>(콘솔 요약)<br/>빠른 확인용"| Report_Short["Print Summary<br/>요약 출력<br/>취약점 개수만 표시"]
    Report_Format -->|"Console Verbose<br/>(콘솔 상세)<br/>전체 정보 확인"| Report_Verbose["Print Detailed<br/>상세 출력<br/>모든 발견사항 표시"]
    Report_Format -->|"HTML Report<br/>(HTML 리포트)<br/>웹 브라우저용"| Report_HTML["Generate HTML<br/>HTML 생성<br/>report.html"]
    Report_Format -->|"CSV Export<br/>(CSV 내보내기)<br/>스프레드시트 분석용"| Report_CSV["Export CSV<br/>CSV 내보내기<br/>results.csv"]
    
    Report_JSON --> Report_Success["Report Success<br/>리포트 생성 완료"]
    Report_Short --> Report_Success
    Report_Verbose --> Report_Success
    Report_HTML --> Report_Success
    Report_CSV --> Report_Success
    
    Report_Success --> Exit_Check{"Vulnerabilities Found?<br/>취약점 발견 여부"}
    Exit_Check -->|"Yes<br/>(발견됨)<br/>CI/CD fail"| End_Vuln["Exit Code 1<br/>종료 코드 1<br/>취약점 발견됨"]
    Exit_Check -->|"No<br/>(없음)<br/>CI/CD pass"| End_Clean["Exit Code 0<br/>종료 코드 0<br/>취약점 없음"]
    
    %% ============================================
    %% 스타일링
    %% ============================================
    classDef errorClass fill:#ff6b6b,stroke:#c92a2a,color:#fff
    classDef successClass fill:#51cf66,stroke:#2f9e44,color:#fff
    classDef processClass fill:#4dabf7,stroke:#1971c2,color:#fff
    classDef decisionClass fill:#ffd43b,stroke:#fab005,color:#000
    
    class CLI_Error,CLI_Net_Error,CLI_Auth_Error,CLI_Plugin_Error,CLI_Other_Error,PKG_S2N_Error,PKG_Gen_Error,PKG_Error_Handle,End_Error,End_Vuln errorClass
    class Report_Success,End_Clean successClass
    class CLI_Setup,CLI_Execute,PKG_Init,PKG_Execute,Report processClass
    class Entry,CLI_Input,CLI_Try,PKG_Import,PKG_Try,Report_Format,Exit_Check,CLI_Retry decisionClass
```
