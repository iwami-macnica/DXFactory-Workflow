# 全体アーキテクチャ

## MVP：単一LoB中心・バッチはサーバ内で実行（将来分離可能）

```mermaid
flowchart LR
  subgraph Users[利用者]
    U1[申請者]:::user
    U2[承認者]:::user
    U3[運用]:::user
  end

  subgraph LoB_PUR[業務アプリA（購買）]
    PUR[購買画面/ロジック]:::app
    SDK[WF クライアントSDK]:::app
  end

  subgraph WF[Workflow Suite]
    UI[WF UI（申請/承認/Inbox）]:::app
    SRV[WFサーバ（申請処理・ルート・タスク・通知 + バッチ実行）]:::app
    DIR_CACHE[WF_Dir（人・組織キャッシュ）]:::app
    DB[(WF DB)]:::db
  end

  DIR[（従業員/組織ディレクトリ：外部）]:::ext
  MAIL[（通知チャネル：メール/Teams）]:::ext
  IDP[(IdP/SSO)]:::ext

  U1 -->|Web| UI
  U2 -->|Web| UI
  U3 -->|Web| UI

  PUR --> SDK -->|WF 公開API（REST/JSON）| SRV
  UI  -->|内部API| SRV
  SRV --> DIR_CACHE -->|参照| DIR
  SRV --> DB
  SRV -->|通知送信| MAIL
  UI  -->|SSO| IDP
  PUR -->|SSO| IDP

  classDef user fill:#eee,stroke:#666,stroke-width:1px,color:#111;
  classDef app  fill:#e8f4ff,stroke:#1f78b4,stroke-width:1px,color:#111;
  classDef db   fill:#fff8e1,stroke:#b58900,stroke-width:1px,color:#111;
  classDef ext  fill:#f5f5f5,stroke:#999,stroke-width:1px,color:#111;
```

---

## 最終構想：複数LoB＋共通SDK＋WF基盤（UI/サーバ/バッチ分離）

```mermaid
flowchart LR
  %% ========== Users ==========
  subgraph Users[利用者]
    U1[申請者]:::user
    U2[承認者]:::user
    U3[運用]:::user
    U4[監査]:::user
  end

  %% ========== LoB Apps (複数業務アプリ) ==========
  subgraph LoB1[業務アプリA（例：購買）]
    PUR[業務画面/ロジック]:::app
    SDK1[WF クライアントSDK<br/>（Contracts / Client / Mapping / Embed）]:::app
  end
  subgraph LoB2[業務アプリB（例：出張）]
    TRV[業務画面/ロジック]:::app
    SDK2[WF クライアントSDK]:::app
  end
  subgraph LoB3[業務アプリC（例：輸出入）]
    EXP[業務画面/ロジック]:::app
    SDK3[WF クライアントSDK]:::app
  end

  %% ========== WF Suite ==========
  subgraph WF[Workflow Suite]
    UI[WF UI（横断画面：申請/承認/Inbox）]:::app
    SRV[WFサーバ（申請処理・ルート・タスク・通知）<br/>内包: WF_Core / WF_Route / WF_Forms / WF_Notify / WF_Admin / WF_Integration / WF_Config]:::app
    DIR_CACHE[WF_Dir（人・組織キャッシュ/アダプタ）]:::app
    DB[(WF DB)]:::db
    JOB[WFバッチ（後続処理・再実行/DLQ）]:::app
  end

  %% ========== External ==========
  DIR[(従業員/組織ディレクトリ：外部)]:::ext
  MAIL[（通知チャネル：メール/Teams）]:::ext
  ERP[(ERP 等：後続連携)]:::ext
  IDP[(IdP/SSO)]:::ext

  %% ========== Flows ==========
  %% Users → WF UI
  U1 -->|Web| UI
  U2 -->|Web| UI
  U3 -->|Web| UI
  U4 -->|Web| UI

  %% LoB → WF
  PUR --> SDK1 -->|WF 公開API（REST/JSON）| SRV
  TRV --> SDK2 -->|WF 公開API（REST/JSON）| SRV
  EXP --> SDK3 -->|WF 公開API（REST/JSON）| SRV

  %% UI ↔ SRV
  UI  -->|内部API（申請/承認/検索/履歴）| SRV

  %% Directory
  SRV --> DIR_CACHE -->|参照| DIR

  %% Storage / 通知 / 後続
  SRV --> DB
  SRV -->|通知送信| MAIL
  SRV -->|ジョブ起票| JOB
  JOB --> DB
  JOB -->|後続連携| ERP

  %% 認証（必要に応じて）
  UI  -->|SSO| IDP
  PUR -->|SSO| IDP
  TRV -->|SSO| IDP
  EXP -->|SSO| IDP

  %% ========== Styles ==========
  classDef user fill:#eee,stroke:#666,stroke-width:1px,color:#111;
  classDef app  fill:#e8f4ff,stroke:#1f78b4,stroke-width:1px,color:#111;
  classDef db   fill:#fff8e1,stroke:#b58900,stroke-width:1px,color:#111;
  classDef ext  fill:#f5f5f5,stroke:#999,stroke-width:1px,color:#111;
```