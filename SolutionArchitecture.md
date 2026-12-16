flowchart LR
    %% ダークトーン・スタイル定義
    classDef edge fill:#22075e,stroke:#b37feb,stroke-width:2px,color:#f9f0ff,font-size:9px;
    classDef app fill:#002766,stroke:#69c0ff,stroke-width:2px,color:#e6f7ff,font-size:9px;
    classDef data fill:#092b00,stroke:#95de64,stroke-width:2px,color:#f6ffed,font-size:9px;
    classDef identity fill:#612500,stroke:#ffc069,stroke-width:2px,color:#fff7e6,font-size:9px;
    classDef ops fill:#1f1f1f,stroke:#8c8c8c,stroke-width:1px,stroke-dasharray: 5 5,color:#f0f0f0,font-size:9px;
    classDef ext fill:#5c0011,stroke:#ff7875,stroke-width:1px,color:#fff1f0,font-size:9px;

    %% 左側：外部・認証基盤
    subgraph LeftCol [認証基盤]
        direction TB
        subgraph External [外部アクター]
            direction TB
            User(["利用者 / ブラウザ"]):::ext
        end

        subgraph Identity [認証]
            direction TB
            Entra["Microsoft Entra External ID"]:::identity
        end
    end

    %% 中央左：エッジ・ゲートウェイ境界
    subgraph EdgeBoundary [エッジ・ゲートウェイ境界]
        direction TB
        subgraph Edge [エッジ・フロントエンド]
            direction TB
            SWA["Azure Static Web Apps<br/>Free"]:::edge
            AFD["Azure Front Door Standard<br/>WAF Custom Rules"]:::edge
        end

        subgraph Gateway [API Gateway]
            direction TB
            APIM["Azure API Management<br/>Consumption"]:::edge
        end

        SWA --> AFD
        AFD --> APIM
    end

    %% 中央右：アプリケーション層
    subgraph Application [アプリケーション]
        direction TB
        ASP["Azure App Service Plan<br/>Linux / P0v3 または S1"]:::ops

        subgraph Slots [デプロイスロット]
            direction TB
            Blue["Production Slot<br/>Blue / ASP.NET Core BFF"]:::app
            Green["Staging Slot<br/>Green / ASP.NET Core BFF"]:::app
            Green -.->|"検証後にSwap"| Blue
        end

        ASP --- Blue
        ASP --- Green
    end

    %% 右側：データ・シークレット層
    subgraph Data [データ・シークレット]
        direction TB
        SQL[("Azure SQL Database<br/>Basic / 5 DTU")]:::data
        KV[("Azure Key Vault<br/>Standard")]:::data
    end

    %% フロー接続（左 → 中央左 → 中央右 → 右）
    User --> SWA
    SWA -.-> Entra
    APIM --> Blue

    Blue --> SQL
    Blue --> KV
    Green --> SQL
    Green --> KV

    %% サブグラフの背景を8桁HEX（#RRGGBBAA）で半透明に設定
    style LeftCol fill:#78829626,stroke:#747d8c
    style External fill:#ff787533,stroke:#ff7875
    style Identity fill:#ffc06933,stroke:#ffc069
    style EdgeBoundary fill:#78829626,stroke:#747d8c
    style Edge fill:#b37feb33,stroke:#b37feb
    style Gateway fill:#b37feb33,stroke:#b37feb
    style Application fill:#69c0ff33,stroke:#69c0ff
    style Slots fill:#1890ff38,stroke:#40a9ff
    style Data fill:#95de6433,stroke:#95de64