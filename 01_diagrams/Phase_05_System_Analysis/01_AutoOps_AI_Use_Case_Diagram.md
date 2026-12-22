# AutoOps AI — Use Case Diagram

```mermaid
%%{init: {
  "theme": "base",
  "flowchart": {
    "htmlLabels": true,
    "curve": "linear",
    "nodeSpacing": 45,
    "rankSpacing": 65,
    "padding": 22,
    "subGraphTitleMargin": {
      "top": 18,
      "bottom": 12
    },
    "useMaxWidth": true
  },
  "themeVariables": {
    "fontFamily": "Arial",
    "fontSize": "15px",
    "lineColor": "#526A83",
    "textColor": "#172B45",
    "clusterBkg": "#F4F7FB",
    "clusterBorder": "#A6B8CA"
  }
}}%%

flowchart LR

    C["CUSTOMER /<br/>BUSINESS USER"]

    subgraph SYS["AUTOOPS AI SYSTEM"]
        direction TB

        subgraph GENERAL["GENERAL REQUEST HANDLING"]
            direction LR
            UC1(["UC-01<br/><br/>Submit a Business<br/>Request"])
            UC6(["UC-06<br/><br/>View Processing<br/>Result"])
        end

        subgraph BUSINESS["BUSINESS WORKFLOWS"]
            direction LR

            subgraph SUPPORT["CUSTOMER SUPPORT"]
                direction TB
                UC2(["UC-02<br/><br/>Process a Customer<br/>Support Inquiry"])
            end

            subgraph SALES["SALES"]
                direction TB
                UC3(["UC-03<br/><br/>Collect and Qualify<br/>Sales Lead<br/>Information"])
            end

            subgraph OPS["OPERATIONS"]
                direction TB
                UC4(["UC-04<br/><br/>Process a Supported<br/>Operational<br/>Request"])
                UC5(["UC-05<br/><br/>Prepare an<br/>Invoice Draft"])
            end
        end
    end

    B["BUSINESS<br/>STAFF"]

    C --- UC1
    C --- UC2
    C --- UC3
    C --- UC4
    C --- UC5
    C --- UC6

    B --- UC1
    B --- UC2
    B --- UC3
    B --- UC4
    B --- UC5
    B --- UC6

    classDef actor fill:#17365D,stroke:#10243A,stroke-width:3px,color:#FFFFFF,font-size:15px,font-weight:bold
    classDef usecase fill:#FFFFFF,stroke:#426789,stroke-width:2px,color:#17365D,font-size:15px

    class C,B actor
    class UC1,UC2,UC3,UC4,UC5,UC6 usecase

    style SYS fill:#F5F8FC,stroke:#17365D,stroke-width:3px,color:#17365D
    style GENERAL fill:#E8EEF6,stroke:#829AB3,stroke-width:2px,color:#17365D
    style BUSINESS fill:#F9FBFD,stroke:#829AB3,stroke-width:2px,color:#17365D
    style SUPPORT fill:#EAF2FA,stroke:#5D83A8,stroke-width:2px,color:#17365D
    style SALES fill:#EAF3F0,stroke:#648F7C,stroke-width:2px,color:#244B3B
    style OPS fill:#EEF1F6,stroke:#7786A0,stroke-width:2px,color:#34445E
```
