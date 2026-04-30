# TrueSight

```mermaid
flowchart LR
    subgraph Servers["Monitored Servers"]
        A1["Linux Server - PATROL Agent"]
        A2["Windows Server - PATROL Agent"]
        A3["Database or Middleware - PATROL Agent with KM"]
    end

    subgraph TSIM["TrueSight Infrastructure Management"]
        B1["Event Management"]
        B2["Performance Management"]
        B3["Service Models"]
    end

    subgraph TSOM["TrueSight Operations Management"]
        C1["AIOps Engine - anomaly detection"]
        C2["Capacity Optimization"]
        C3["Dashboards"]
    end

    subgraph Remedy["BMC Remedy ITSM"]
        R1["Incident Management"]
        R2["Change Management"]
        R3["CMDB"]
    end

    subgraph Integrations["External Integrations"]
        D1["ServiceNow ITSM"]
        D2["Third Party Monitoring - snmp or log or api"]
    end

    A1 -->|metrics and events| TSIM
    A2 -->|metrics and events| TSIM
    A3 -->|km data| TSIM

    TSIM -->|correlated events| TSOM
    TSOM -->|insights or rca| TSIM

    TSIM -->|incidents or alerts| D1
    TSIM -->|incidents or alerts| R1
    TSIM -->|topology or ci sync| R3
    TSIM -->|topology or ci sync| D1

    D2 -->|external events| TSIM


```

## TrueSight Infrastructure Management (TSIM)
事件管理、性能管理、拓扑、告警

## TrueSight Operations Management (TSOM)
AIOps、异常检测、噪声抑制、RCA
## TrueSight Capacity Optimization (TSCO)
容量规划、预测、资源分析