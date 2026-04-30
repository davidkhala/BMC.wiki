monitoring, event process, AIOps

```mermaid
flowchart LR
    subgraph Servers["Monitored Servers"]
        A1[Linux Server<br/>PATROL Agent]
        A2[Windows Server<br/>PATROL Agent]
        A3[Database / Middleware<br/>PATROL Agent + KM]
    end

    subgraph TSIM["TrueSight Infrastructure Management (TSIM)"]
        B1[Event Management]
        B2[Performance Management]
        B3[Service Models]
    end

    subgraph TSOM["TrueSight Operations Management (TSOM)"]
        C1[AIOps Engine<br/>Anomaly Detection]
        C2[Capacity Optimization]
        C3[Dashboards]
    end

    subgraph Integrations["External Integrations"]
        D1[ServiceNow / Remedy ITSM]
        D2[3rd-party Monitoring (SNMP, Log, API)]
        D3[CMDB]
    end

    A1 -->|Metrics / Events| TSIM
    A2 -->|Metrics / Events| TSIM
    A3 -->|KM Data| TSIM

    TSIM -->|Correlated Events| TSOM
    TSOM -->|Insights / RCA| TSIM

    TSIM -->|Incidents / Alerts| D1
    TSIM -->|Topology / CI Sync| D3
    D2 -->|External Events| TSIM


```