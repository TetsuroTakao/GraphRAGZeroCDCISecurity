```mermaid
%%{init: {'themeVariables': {'fontSize': '14px'}, 'flowchart': {'padding': 24, 'subGraphTitleMargin': {'top': 10, 'bottom': 12}}}}%%
flowchart LR
    %% ダークトーン・スタイル定義
    classDef edge fill:#22075e,stroke:#b37feb,stroke-width:2px,color:#f9f0ff,font-size:14px;
    classDef app fill:#002766,stroke:#69c0ff,stroke-width:2px,color:#e6f7ff,font-size:14px;
    classDef data fill:#092b00,stroke:#95de64,stroke-width:2px,color:#f6ffed,font-size:14px;
    classDef ext fill:#5c0011,stroke:#ff7875,stroke-width:1px,color:#fff1f0,font-size:14px;

    %% 外部アクター
    User(["ブラウザ"]):::ext

    %% Azure 基盤
    subgraph Azure [Azure]
        direction LR

        subgraph Edge [エッジ・フロントエンド]
            direction TB
            SWA["Static Web Apps"]:::edge
            AFD["Front Door<br/>WAF Custom Rules"]:::edge
            SWA -->|"API Request"| AFD
        end

        subgraph App [App Service Plan / Linux]
            direction TB
            Blue["Blue<br/>ASP.NET Core BFF"]:::app
            Green["Green<br/>ASP.NET Core BFF"]:::app
            Green -.->|"Swap"| Blue
        end

        subgraph Data [データ・シークレット]
            direction TB
            KV[("Key Vault")]:::data
            SQL[("Azure SQL Database")]:::data
        end
    end

    %% フロー接続
    User --> SWA
    AFD -->|"HTTPS"| Blue
    Blue -->|"Managed Identity"| KV
    Blue -->|"DB Connection"| SQL
    User -.->|"直接アクセスの検証"| Blue

    %% サブグラフの背景を8桁HEX（#RRGGBBAA）で半透明に設定（Azureは透明）
    style Azure fill:transparent,stroke:#747d8c
    style Edge fill:#b37feb33,stroke:#b37feb
    style App fill:#69c0ff33,stroke:#69c0ff
    style Data fill:#95de6433,stroke:#95de64
```