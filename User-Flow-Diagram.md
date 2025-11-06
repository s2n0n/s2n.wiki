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
    Start["S2N Scanner"] --> Entry{Entry Point}
    
    %% ============================================
    %% CLI Flow - 커맨드라인 인터페이스 흐름
    %% 사용자가 터미널에서 s2n 명령어를 실행하는 경우
    %% ============================================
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
