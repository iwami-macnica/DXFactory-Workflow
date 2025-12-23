# MVPスコープ（PUR：購買申請）

## 1. 目的 / ゴール
- **購買申請**を対象に、**各業務アプリ（LoB）からWF基盤に申請を起票→承認完了まで**を一気通貫で実現する。
- 将来の「複数LoB」「外販」を見据え、**疎結合（SDK + 公開API）**と**テンプレ駆動フォーム**で拡張性を確保。
- 最小コストで運用開始できるよう、**UI/運用**の必要最低限に絞る。

---

## 2. スコープ範囲（In / Out）

### 2.1 In-Scope（MVPで必ず提供）
- **対象業務アプリ**：購買アプリ（`APP_PUR`）のみ  
  - LoB→WF連携は **WF クライアントSDK**（Contracts / Client / Mapping / Embed）を使用
- **基本フロー**（イベント別シーケンス：参照→ `05-01〜05-06`）
  1. 申請送信（Submit）
  2. 承認（Approve）
  3. 差戻し・再申請（Reject & Resubmit）
  4. 保留（Hold：非ブロッキング）
  5. 取下げ（Withdraw：一人でも承認済なら不可）
  6. 最終承認・通知・後続ジョブ起票（Finalize + Notify + AfterJob）
- **WF UI（横断画面）**
  - Inbox（自分のタスク一覧）、申請詳細（テンプレレンダ）、承認/差戻し/保留、履歴表示
- **申請データ**
  - ヘッダ：`Request + FieldValue（EAV）`
  - 明細：`LineRow + FieldValueLine（EAV行）`（repeatableセクション）
  - 添付：`RequestAttachment`（任意）
- **ルート定義（WF_Route）**
  - `RouteDefinition → RouteRule → (RuleCondition, RouteStep)`（**Rule直下にStep**、StepSetなし）
  - 例ルール：  
    - `totalCost <= 50,000` → ルートA  
    - `50,000 < totalCost <= 300,000` → ルートB  
    - `totalCost > 300,000` → ルートC  
    - フォールバック（その他） → ルートZ
  - 承認者解決：`TargetType（ORG_MANAGER / ROLE / PERSON / LOOKUP）` + `SelfApprovalPolicy` + 代理（`Dir_Delegation`）
- **通知（WF_Notify）**：`OnSubmit / OnApprove / OnReject / OnHold / OnFinal`（テンプレ適用）
- **ディレクトリ（WF_Dir）**：人・組織・ロールの**参照（キャッシュ/アダプタ）**  
  - MVPでは**読み取り専用**（CSVまたは簡易同期）
- **公開契約（WF サーバAPI）**：`/api/v1/...`  
  - Draft作成/同期/URL取得/状態参照（詳細は「06_公開契約（SRV）」）
- **採番**：`WF_Admin.CodeSequence`（年度+連番）
- **監査**：`Approval`（誰が・何を・いつ・コメント）、`NotificationLog`、`RouteResolution`

### 2.2 Out-of-Scope（MVP以降に検討）
- 複数LoB同時リリース（MVPは購買のみ）
- 複雑なエスカレーション/リマインド運用（期限超過の自動再割当など）
- 高度な検索・レポート（全文検索、BI連携）
- WFバッチの**別アプリ分離**（MVPはWFサーバ内のスケジュールで代替）
- 申請テンプレ・通知テンプレの多言語化（日本語のみ）
- モバイルオフライン
- 行レベルの承認（Line単位のStep/Task）

---

## 3. 役割 / ロール
- **申請者（User）**：自分のDraft編集、送信、取下げ（未承認時）
- **承認者（Approver）**：割当タスクの処理（承認/差戻し/保留）
- **運用（Operator）**：ルート/テンプレ管理、タスク運用（例外対応）、閲覧付与
- **管理者（Admin）**：全体管理、採番/設定
- **監査（Auditor）**：閲覧のみ（編集不可）

---

## 4. 画面スコープ（MVP）
- **LoB（APP_PUR）**
  - 購買登録画面（LoB）  
    - 入力 → `WF クライアントSDK`で **Draft作成/ヘッダ・明細同期**  
    - 「WFで確認」ボタン → WF UIへディープリンク
- **WF UI**
  - Inbox（自分のタスク）
  - 申請詳細（テンプレレンダ：ヘッダ/明細/添付/履歴/現在ステップ）
  - 操作：承認/差戻し（コメント必須）/保留/取下げ（条件付）
- **管理UI（最小）**
  - ルート定義：`Definition / Rule / Condition / Step` CRUD
  - フォーム定義：`FormTemplate / Section / Field / Option` CRUD
  - 採番設定：`CodeSequence`
  - ディレクトリ取り込み（簡易）：CSVインポート or 同期ボタン（任意）

---

## 5. データ設計（要約）
- **ヘッダ（EAV）**：`FieldValue(fieldCode, value*)`
- **明細（EAV）**：`LineRow(seq, sectionCode) + FieldValueLine(fieldCode, value*)`
- **合計金額**：イベントで再計算し `Request.route_TotalCost` へ反映（ルール評価の入力）
- **版の固定**：`Request.formTemplateCodeUsed / formTemplateVersionUsed` を保存
- **必須インデックス**  
  - `LineRow`: `(Request, sectionCode, seq)` 複合一意  
  - `FieldValueLine`: `(LineRow, fieldCode)` 複合一意  
  - `FieldValue`: `(Request, fieldCode)` 複合一意  
  - `Request`: `requestNo` 一意、`state + submittedAt` など

> 詳細は「02_ドメインモデル」を参照。

---

## 6. 連携 / 契約
- **WF クライアントSDK（LoB配布）**  
  - Contracts（DTO/Enum）、Client（APIラッパ）、Mapping雛形、Embed（参照UIパーツ）
- **主要API（例）**  
  - `EnsureDraft(externalRef, requestType) -> RequestId`  
  - `SyncHeader(RequestId, ReqHeaderDTO)` / `SyncLines(RequestId, List<ReqLineDTO>)`  
  - `GetRequestUrl(RequestId)` / `GetStatusByExternalRef(externalRef)`  
- **Idempotency**：`externalRef` で同一性を担保  
- **APIバージョン**：`/api/v1`（破壊的変更は `/v2` 追加）

> 詳細は「06_公開契約（SRV）」を参照。

---

## 7. 非機能（MVPの最小要件）
- **可用性**：業務時間帯（平日 8:00〜20:00）で安定稼働
- **性能（目安）**：申請詳細/承認操作の体感 < 約1.5s、Inboxの初回表示 < 約2s（10〜50件想定）
- **監査**：全操作は `Approval / NotificationLog / RouteResolution` に記録
- **権限**：エンティティアクセスはロールごとの読み書きで制約（User / Approver / Operator / Admin / Auditor）
- **バックアップ**：DB日次バックアップ＋リストア手順（運用ドキュメント）

---

## 8. 受け入れ基準（DoD）
- **E2E 1**：金額 30,000 円 → ルートA → 課長のみ承認 → 最終承認・通知  
- **E2E 2**：金額 120,000 円 → ルートB → 課長→部長 → 最終承認・通知  
- **E2E 3**：金額 3,000,000 円 → ルートC → 課長→部長→本部長 → 最終承認・通知  
- **E2E 4**：差戻し → 申請者修正 → 再申請で正しく再評価・再割当  
- **E2E 5**：取下げ：未承認なら可／誰か承認済なら不可  
- **E2E 6**：保留：当該タスクのみ保留、他承認者は処理可能  
- **監査**：全E2Eで `Approval / RouteResolution / NotificationLog` が整合すること  
- **UI**：Inbox/詳細/履歴/操作がロール別に期待どおり表示・不可視制御されること

---

## 9. 前提 / 制約
- IdP（SSO）は既存環境を利用（UI/LoBで共通）
- ディレクトリは**読み取り専用**（CSVまたは簡易同期で初期投入）
- 申請テンプレは**日本語のみ**、レイアウトは標準レンダラを使用
- 通知は**メール or Teams**のいずれか（両対応可、テンプレ1言語）

---

## 10. リスク / 対策
- **ルート/テンプレ設計の複雑化** → ガイドラインとレビュー（Ruleのfirst-match、Fallback必須）  
- **ディレクトリの差異** → WF_Dirで吸収、SDK/AdapterでLoBから隠蔽  
- **EAVの性能** → インデックス徹底、画面はVMで描画、重い集計はヘッダへ反映  
- **通知失敗** → 送信結果を `NotificationLog` に記録、再送ポリシを運用に記載

---

## 11. 成果物（このページからのリンク）
- **05_イベント別シーケンス図**：`05-01 〜 05-06`  
- **04_ワークフロー設計（ER/ルール）**  
- **03_フォーム設計（テンプレ/表示条件/レンダラ）**  
- **02_ドメインモデル（全エンティティ/Enum/権限）**  
- **06_公開契約（SRV）/I/F（API/DTO/エラー）**  
- **01_全体アーキテクチャ（LoB×SDK×WF）**

---

### 付記：運用の最小ToDo（初期セットアップ）
- ルート定義：`A/B/C/Z` の Rule/Condition/Step を登録
- フォームテンプレ：`PUR-STD-v1` を有効化、必要なFieldを定義
- 採番：`PUR-YYYY-#####` の `CodeSequence` を登録
- ディレクトリ：人/組織/ロール（最低限のCSV）を投入
- 通知：`OnSubmit / OnFinal` のテンプレを1言語で用意