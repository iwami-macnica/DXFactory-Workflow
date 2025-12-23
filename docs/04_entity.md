# エンティティ一覧

## モジュールロール

- 申請者（User）
- 承認者（Approver）
- 運用（Operator）
- 管理者（Admin）
- 監査（Auditor）

## WF_Core（申請ライフサイクル／履歴／ToDo／動的ステップ・添付）

### Request（申請ヘッダ）

- 目的：申請の主レコード。ライフサイクル、ルート判定用属性、外部相関を保持。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | RequestNo | String(30) | ◯ |  | 申請番号（例：`PUR-2025-00001`） |
    | WorkflowCode | String(200) |  |  | Workflowコード |
    | Title | String(120) |  |  | 件名 |
    | State | RequestState | ◯ | Draft | 申請状態 |
    | AnchorOrgId | String(64) |  |  | 提出時の所属組織IDスナップショット |
    | SubmittedAt | Date and time |  |  | `state ≥ Submitted` で必須となる送信時刻 |
    | RouteTotalCost | Decimal(20,8) |  | 0.00 | ルート判定用合計金額 |
    | ExternalRef | String(64) |  |  | 外部システム連携キー |
    | CallbackUrl | String(200) |  |  | 呼出元の画面をRESTAPIで呼び出すためのURL |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
    | CurrentRound | Integer |  | 1 | 現在のラウンド |
- アソシエーション
    - **applicant**：Request **(0..*)** → **(1)** DirPerson — 申請者。[必須]
    - **registrator**：Request **(0..*)** → **(1)** DirPerson — 登録者。[必須]

- インデックス（属性のみ）
    - RequestNo
    - State, SubmittedAt（複合）
- 削除時
    - Draft のみ削除可（送信後は不可）
    - Draft 削除時は子（steps／attachments／fieldValues／lineItems／…）をカスケード削除
    - 監査方針により `Approval`／`NotificationLog` は保持可
- 権限
    - **User**：自分が申請者の申請を閲覧可／**Draftのみ編集可**
    - **Approver**：自分宛タスクに紐づく申請を閲覧可（編集不可）
    - **Operator**：全件閲覧可／限定的な運用更新可
    - **Admin**：全件閲覧・編集可
    - **Auditor**：全件閲覧可（編集不可）

### Approval（操作履歴）

- 目的：誰が・いつ・何を行ったかの監査記録。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | ApprovalSeq | Integer | ◯ |  | 操作履歴番号 |
    | Action | ApprovalAction | ◯ |  | Submit/Approve/Reject/Hold/Withdraw/Resubmit |
    | ActionAt | Date and time | ◯ | now | 実施時刻 |
    | Comment | String(500) |  |  | コメント（Reject/Hold時は必須推奨） |
    | IsDelegated | Boolean | ◯ | false | 代理実施フラグ |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
    | TargetRound | Integer |  | 0 | 対象のラウンド |
- アソシエーション
    - **request**：Approval **(*)** → **(1)** Request — 対象申請。[必須]
    - **routestep**：Approval **(*)** → **(1)** RouteStep — ステップ定義。[必須]
- インデックス
    - ActionAt
- 削除時
    - 直接削除不可（Request Draft のカスケード時のみ削除）
- 権限
    - **User**：自分の申請の履歴のみ閲覧可
    - **Approver / Operator / Admin / Auditor**：全件閲覧（編集不可）
    - **Admin**：全件閲覧・編集可

### WfTask（承認待ちタスク）

- 目的：
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | Status | TaskStatus | ◯ |  | タスク状態 |
    | CreatedAt | Date and time | ◯ |  | 生成時刻 |
    | DueOn | Date and time |  |  | 期限 |
    | Priority | Integer |  | 0 | 優先度 |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    - **request**：WfTask **(*)** → **(1)** Request — 対象申請。[必須]
    - **requeststep**：WfTask **(*)** → **(1)** RequestStep —動的ステップ 。[必須]
    - **assignee**：WfTask **(*)** → **(1)** Account — 担当者。[必須]
    - **usertask**：WfTask **(*)** → **(1)** WorkflowUserTask — ワークフローユーザタスク。[必須]
- インデックス
    - Status
    - CreatedAt
- 削除時
    - Request 削除でカスケード
    - 単独削除は Operator/Admin の例外対応のみ
- 権限
    - **Approver**：自分宛タスクの閲覧・承認/却下可
    - **Operator**：全件閲覧可／再割当等の運用更新可
    - **Admin**：全件閲覧・編集可
    - **User / Auditor**：通常閲覧不可（要件により可）

### RequestStep（動的ステップ）

- 目的：RouteStep の実体化（申請ごとの進捗）。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | StepSeq | Integer | ◯ | 0 | 実行順（1..N） |
    | StepKind | StepKind | ◯ | APPROVAL | 種別 |
    | ApprovalMode | ApprovalMode | ◯ | ANY | 任意/全員/定足数 |
    | QuorumK | Integer |  | 0 | 定足数（QUORUM時） |
    | Status | String(16) | ◯ | Pending | Pending/Active/Completed/Skipped 等 |
    | StartedAt | Date and time |  |  | 開始時刻 |
    | CompletedAt | Date and time |  |  | 完了時刻 |
    | RouteStepRef | String(36) |  |  | 生成元 RouteStep の識別子 |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
    | TargetRound | Integer |  | 0 | 対象のラウンド |- アソシエーション
    - **request**：RequestStep **(*)** → **(1)** Request — 親申請。[必須]
    - **routestep**：RequestStep **(*)** → **(1)** RouteStep — ステップ定義。[必須]
- インデックス
    - StepSeq
- 削除時
    - Request 削除でカスケード（単独削除不可）
- 権限
    - **Approver**：関与申請のステップ閲覧可
    - **Operator**：全件閲覧可
    - **Admin**：閲覧・編集可
    - **User / Auditor**：閲覧可（編集不可）

### RequestAttachment（申請添付）

- 目的：FileDocument 派生 + 区分/備考のメタ情報。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | Category | String(30) |  |  | 添付の区分 |
    | Note | String(200) |  |  | 備考 |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    - **request**：RequestAttachment **(*)** → **(1)** Request — 親申請。[必須]
    - **uploadedBy**：RequestAttachment **(*)** → **(1)** Account — アップロード者。
- インデックス
- 削除時
    - Request 削除でカスケード
    - Draft 中は申請者が削除可／送信後は Operator/Admin のみ
- 権限
    - **User**：自分の Draft 申請の添付は閲覧・編集可
    - **Approver**：対象申請の添付を閲覧可
    - **Operator / Admin**：全件閲覧・編集可
    - **Auditor**：閲覧可

## WF_Forms（テンプレ駆動フォーム）

### FormTemplate（フォームテンプレ）

- 目的：テンプレ駆動フォームの版管理・有効化。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | TemplateCode | String(30) | ◯ |  | テンプレコード（ユニーク） |
    | Name | String(80) | ◯ |  | 名称 |
    | Version | Integer |  | 1 | 版 |
    | IsActive | Boolean | ◯ | false | 有効/無効 |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
- インデックス
    - TemplateCode
    - IsActive
- 削除時
    - 参照ありは削除不可（`isActive=false` で無効化）
    - 未参照のみ削除可
- 権限
    - **Operator**：閲覧可
    - **Admin**：閲覧・編集可
    - **Auditor**：閲覧可

### FormSection（セクション）

- 目的：見出し・表示順・可視条件。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | FormSectionCode | Integer | ◯ |  | フォームセクションを一意に特定するコード |
    | DisplayOrder | Integer | ◯ |  | 表示順 |
    | Title | String(80) | ◯ |  | セクション見出し |
    | IsDisplayLine | Boolean | ◯ | false | 表示/非表示 |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    - **template**：FormSection **(*)** → **(1)** FormTemplate — 親テンプレ。[必須]
- インデックス
    - DisplayOrder
- 削除時
    - 親テンプレ削除でカスケード
- 権限
    - **Operator**：閲覧可
    - **Admin**：閲覧・編集可
    - **Auditor**：閲覧可

### FormField（フィールド定義）

- 目的：型・ラベル・可視/必須/初期値の式。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | FormFieldCode | String(40) | ◯ |  | フィールドコード（テンプレ内一意） |
    | DataType | AttrDataType | ◯ |  | データ型 |
    | Label | String(80) | ◯ |  | 表示ラベル |
    | DisplayOrder | Integer |  |  | 表示順 |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    - **section**：FormField **(*)** → **(1)** FormSection — 親セクション。[必須]
- インデックス
    - FormFieldCode
- 削除時
    - 親テンプレ削除でカスケード
- 権限
    - **Operator**：閲覧可
    - **Admin**：閲覧・編集可
    - **Auditor**：閲覧可

### FieldValue（フォーム値）

- 目的：テンプレ定義に対応する入力値（型別列のいずれかを使用）。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | FormFieldCode | String(40) | ◯ |  | フィールドコード（論理一意は `request + fieldCode` で担保） |
    | ValueText | String(2000) |  |  | 文字列値 |
    | ValueDecimal | Decimal(20,8) |  |  | 数値値 |
    | ValueDate | Date and time |  |  | 日付値 |
    | ValueBoolean | Boolean | ◯ | false | 真偽値 |
    | ValueEnumCode | String(40) |  |  | 列挙コード |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    - **request**：FieldValue **(*)** → **(1)** Request — 親申請。[必須]
- インデックス
    - FormFieldCode
- 削除時
    - Request 削除でカスケード
    - 単独削除はレンダラ経由の更新に限定
- 権限
    - **User**：自分の Draft 申請の値は閲覧・編集可
    - **Approver**：対象申請の値を閲覧可
    - **Operator / Admin**：閲覧・編集可
    - **Auditor**：閲覧可

### FieldValueLine（セクション毎の表示項目の値を格納するフォーム）

- 目的：セクション内に表示する一覧項目の値。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | FormSectionCode | String(40) | ◯ |  | フィールドコード（論理一意は `formSectionCode + fieldCode` で担保） |
    | FormFieldCode | String(40) | ◯ |  | フォームフィールドコード |
    | Seq | Integer |  |  | 行番号（一覧でのみ使用） |
    | ValueText | String(2000) |  |  | 文字列値 |
    | ValueDecimal | Decimal(20,8) |  |  | 数値値 |
    | ValueDate | Date and time |  |  | 日付値 |
    | ValueBoolean | Boolean |  | false | 真偽値 |
    | ValueEnumCode | String(40) |  |  | 列挙コード |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    - **request**：FieldValueLine **(*)** → **(1)** Request — 親申請。[必須]
- インデックス
    - FormFieldCode
- 削除時
    - Request 削除でカスケード
    - 単独削除はレンダラ経由の更新に限定
- 権限
    - **User**：自分の Draft 申請の値は閲覧・編集可
    - **Approver**：対象申請の値を閲覧可
    - **Operator / Admin**：閲覧・編集可
    - **Auditor**：閲覧可

### FormRouteConditionAttrField（承認ルート毎の承認条件の紐づけ項目）

- 目的：承認ルート毎の承認条件の紐づけ項目。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | AttrCode | String(40) | ◯ |  | RouteDefinition毎の承認判定項目 |
    | DataType | AttrDataType | ◯ |  | データ型 |
    | Label | String(80) |  |  | 表示ラベル |
    | DisplayOrder | Integer |  |  | 表示順 |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    - **template**：FormRouteConditionAttrField **(*)** → **(1)** FormTemplate — 親フォームテンプレート。[必須]
- インデックス
    - AttrCode
- 削除時
    - Request 削除でカスケード
    - 単独削除はレンダラ経由の更新に限定
- 権限
    - **User**：自分の Draft 申請の値は閲覧・編集可
    - **Approver**：対象申請の値を閲覧可
    - **Operator / Admin**：閲覧・編集可
    - **Auditor**：閲覧可

### FormRouteStepAttrField（承認ルート毎のStepの承認担当の紐づけ項目）

- 目的：承認ルート毎のStepの承認担当の紐づけ項目。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | AttrCode | String(40) | ◯ |  | RouteDefinition毎の承認判定項目 |
    | Label | String(80) |  |  | 表示ラベル |
    | DisplayOrder | Integer |  |  | 表示順 |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    - **template**：FormRouteStepAttrField **(*)** → **(1)** FormTemplate — 親フォームテンプレート。[必須]
- インデックス
    - AttrCode
- 削除時
    - Request 削除でカスケード
    - 単独削除はレンダラ経由の更新に限定
- 権限
    - **User**：自分の Draft 申請の値は閲覧・編集可
    - **Approver**：対象申請の値を閲覧可
    - **Operator / Admin**：閲覧・編集可
    - **Auditor**：閲覧可



## WF_Route（承認ルート／条件／ステップ／属性／採用結果／上長スナップショット）

### RouteDefinition（ルートヘッダ）

- 目的：ルール・ステップを束ねる承認ルート。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | WorkflowCode | String(30) | ◯ |  | 対象WF |
    | Name | String(80) | ◯ |  | 名称 |
    | Category | String(30) | ◯ |  | カテゴリー |
    | WorkflowPrefix | String(10) | ◯ |  | WF接頭辞 |
    | RestUrl | String(200) | ◯ |  | REST API呼び出しURL |
    | Version | Integer |  | 0 | 版 |
    | EffectiveFrom | Date and time |  |  | 適用開始 |
    | EffectiveTo | Date and time |  |  | 適用終了 |
    | IsActive | Boolean | ◯ | false | 有効/無効 |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    - **template**：RouteDefinition **(*)** → **(1)** FormTemplate — テンプレート。[必須]

- インデックス
    - WorkflowCode
    - IsActive
- 削除時
    - 原則削除せず無効化（`isActive=false`）
    - 未参照のみ削除可
- 権限
    - **Operator**：閲覧可
    - **Admin**：閲覧・編集可
    - **Auditor**：閲覧可

### RouteRule（評価ルール）

- 目的：優先順で評価される条件グループ。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | ApprovalRouteCode | Integer | ◯ |  | 承認ルートコード |
    | Name | String(80) | ◯ |  | 表示名 |
    | DecisionOrder | Integer |  |  | 優先順 |
    | ConditionType | ConditionType |  |  | 条件タイプ |
    | CustomCondition | String(200) |  |  | カスタム条件 |
    | IsActive | Boolean | ◯ | false | 有効/無効 |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    - **definition**：RouteRule **(*)** → **(1)** RouteDefinition — 親ルート。[必須]
- インデックス
    - ApprovalRouteCode
- 削除時
    - 親ルート削除でカスケード
- 権限
    - **Operator / Admin**：閲覧・編集可
    - **Auditor**：閲覧可

### RuleCondition（判定条件）

- 目的：属性＋演算子＋値（グループ内 AND／グループ間 OR）。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | Seq | Integer | ◯ |  | グループ内順序 |
    | AttrCode | String(40) | ◯ |  | 評価対象属性コード |
    | Operator | ConditionOperator | ◯ | EQ | 演算子 |
    | ValueText / ValueDecimal / ValueDate / ValueBoolean / ValueEnumCode | （型別） |  |  | 比較値（型に応じて使用） |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    - **rule**：RuleCondition **(*)** → **(1)** RouteRule — 親ルール。[必須]
    - **attrfield**：RuleCondition **(*)** → **(1)** FormRouteConditionAttrField — 親属性フィールド。[必須]
- インデックス
    - Seq
- 削除時
    - 親ルール削除でカスケード
- 権限
    - **Operator / Admin**：閲覧・編集可
    - **Auditor**：閲覧可

### RouteStep（ステップ定義）

- 目的：対象者集合・承認モード・自己承認ポリシー等を宣言。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | Seq | Integer | ◯ |  | 実行順 |
    | StepKind | StepKind | ◯ | APPROVAL | 種別 |
    | TargetType | TargetType | ◯ | ORG_MANAGER | 対象指定方法 |
    | TargetPersonId | String(200) |  |  | PERSON 指定時に使用 |
    | TargetOrgId | String(200) |  |  | ORG/ORG_MANAGER 指定時に使用 |
    | TargetRoleCode | String(200) |  |  | ROLE 指定時に使用 |
    | Level | Integer |  | 0 | ORG_MANAGER の段数 |
    | ApprovalMode | ApprovalMode | ◯ | ANY | 任意/全員/定足数 |
    | QuorumK | Integer |  | 0 | 定足数（QUORUM時） |
    | AutoApproval | Boolean | ◯ | false | 自動承認 |
    | DisplayName | String(200) |  |  | 表示名 |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    - **rule**：RouteStep **(1)** → **(1..*)** RouteRule — 親ルール。[必須]
    - **attrfield**：RouteStep **(1)** → **(1..*)** FormRouteStepAttrField — 親属性フィールド。[必須]
- インデックス
    - Seq
- 削除時
    - 親ルート削除でカスケード
- 権限
    - **Operator / Admin**：閲覧・編集可
    - **Auditor**：閲覧可



### RouteResolution（採用結果）

- 目的：申請ごとに採用されたルートと一致ルールを記録。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | ResolvedAt | Date and time | ◯ | now | 判定時刻 |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    - **request**：RouteResolution **(1)** → **(0..1)** Request — 対象申請。[必須]
    - **definition**：RouteResolution **(*)** → **(1)** RouteDefinition — 採用ルート。[必須]
    - **matchedRule**：RouteResolution **(*)** → **(1)** RouteRule — 一致ルール（任意）。
- インデックス
- 削除時
    - Request 削除でカスケード
    - 直接削除不可（監査保全）
- 権限
    - **User / Approver**：関与申請の結果を閲覧可
    - **Operator**：全件閲覧可
    - **Admin**：閲覧・編集可
    - **Auditor**：閲覧可

### RequestManagerSlot（上長スナップショット）

- 目的：提出時点の上長チェーン（n段）を固定保存。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | Level | Integer | ◯ | 0 | n段目（1=直属） |
    | PersonId | String(64) |  |  | 人ID |
    | OrgId | String(64) |  |  | 組織ID |
    | DisplayName | String(80) |  |  | 表示名 |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    - **request**：RequestManagerSlot **(1)** → **(0..*)** Request — 対象申請。[必須]
- インデックス
    - Level
- 削除時
    - Request 削除でカスケード
    - 直接削除不可
- 権限
    - **Approver**：関与申請のスロット閲覧可
    - **Operator / Admin / Auditor**：全件閲覧可

## WF_Admin（運用設定／採番／閲覧付与）

### WFDefinition（WF単位の設定）

- 目的：採番Prefix／既定テンプレ／有効状態を管理。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | WorkflowCode | String(30) | ◯ |  | WFコード（ユニーク） |
    | Name | String(80) | ◯ |  | 名称 |
    | RequestNoPrefix | String(10) | ◯ |  | 採番プレフィックス |
    | IsActive | Boolean | ◯ | false | 有効/無効 |
    | Version | Integer |  | 0 | 版 |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
- インデックス
    - WorkflowCode
- 削除時
    - 原則無効化（参照ありは削除不可）
    - 未参照のみ削除可
- 権限
    - **Operator**：閲覧可
    - **Admin**：閲覧・編集可
    - **Auditor**：閲覧可

### CodeSequence（採番）

- 目的：`prefix + year` ごとの連番管理。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | Prefix | String(10) | ◯ |  | プレフィックス |
    | Year | Integer | ◯ | 0 | 西暦（YYYY） |
    | CurrentNo | Integer | ◯ | 0 | 現在値 |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    
    （なし）
    
- インデックス
    - Prefix, Year（複合）
- 削除時
    
    未使用時のみ削除可
    
- 権限
    - **Admin**：閲覧・編集可
    - **（他ロール）**：通常非公開

### RequestViewer（閲覧付与）

- 目的：申請への追加閲覧権限（人/組織/ロール）を付与。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | TargetType | String(10) | ◯ | PERSON | PERSON/ORG/ROLE |
    | TargetId | String(64) | ◯ |  | 付与対象ID（論理一意：`request,targetType,targetId`） |
    | ValidFrom | Date and time |  |  | 有効開始 |
    | ValidTo | Date and time |  |  | 有効終了 |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    - **request**：RequestViewer **(*)** → **(1)** Request — 対象申請。[必須]
    - **grantedBy**：RequestViewer **(*)** → **(1)** Account — 付与者。[必須]
- インデックス
    - TargetType, TargetId（複合）
- 削除時
    - Request 削除でカスケード
    - 単独削除可（運用者/管理者）
- 権限
    - **Operator / Admin**：閲覧・編集可
    - **Auditor**：閲覧可

## WF_Notify（通知）

### NotificationTemplate（通知テンプレ）

- 目的：件名・本文・言語・チャネルのテンプレ。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | Code | String(40) | ◯ |  | テンプレコード（ユニーク） |
    | Channel | NotificationChannel | ◯ | Email | チャネル |
    | Locale | String(10) |  | ja-JP | 言語 |
    | SubjectTpl | String(200) | ◯ |  | 件名テンプレ |
    | BodyTpl | String(4000) | ◯ |  | 本文テンプレ |
    | IsActive | Boolean | ◯ | false | 有効/無効 |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    
    （なし：送信時に参照）
    
- インデックス
    - Code
- 削除時
    
    原則無効化（未参照のみ削除可）
    
- 権限
    - **Operator**：閲覧可
    - **Admin**：閲覧・編集可
    - **Auditor**：閲覧可

### NotificationLog（送信ログ）

- 目的：宛先・件名・本文・結果のスナップショット。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | Event | NotificationEvent | ◯ |  | イベント種別 |
    | Recipients | String(2000) | ◯ |  | 宛先（;区切り 等） |
    | Subject | String(200) | ◯ |  | 件名スナップショット |
    | Body | String(4000) | ◯ |  | 本文スナップショット |
    | SentAt | Date and time |  |  | 送信時刻 |
    | Status | String(10) | ◯ | Succeeded | 送信結果 |
    | LastError | String(1000) |  |  | 直近エラー |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    - **request**：NotificationLog **(*)** → **(1)** Request — 関連申請（任意）。
- インデックス
    - Event, SentAt（複合）
- 削除時
    - 削除不可（監査保全）
    - 長期保存はアーカイブで対応
- 権限
    - **Operator / Admin / Auditor**：閲覧可

## WF_Dir（Directory 抽象：人・組織・ロール・代理）

### DirPerson（人）

- 目的：外部ディレクトリの人情報キャッシュ。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | PersonCode | String(64) | ◯ |  | 人ID（ユニーク） |
    | DisplayName | String(80) | ◯ |  | 表示名 |
    | Email | String(120) |  |  | メール |
    | Grade | String(16) |  |  | 等級 |
    | ExternalIds | String(4000) |  | {} | 外部ID(JSON) |
    | CachedAt | Date and time | ◯ | now | 取得時刻 |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    - **account**：DirPerson **(1)** → **(1)** Account — アカウント。
- インデックス
    - PersonCode
- 削除時
    - ディレクトリ同期で上書き/無効化
- 権限
    - **Operator**：閲覧可
    - **Admin**：閲覧・編集可（再取込/クリア）
    - **Auditor**：閲覧可

### DirOrg（組織）

- 目的：組織ツリーのキャッシュ。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | OrgCode | String(64) | ◯ |  | 組織ID（ユニーク） |
    | Name | String(80) | ◯ |  | 名称 |
    | OrgLevel | String(3) |  |  | 組織レベル |
    | OrgType | String(16) |  |  | 種別 |
    | Path | String(400) |  |  | ツリーパス |
    | StartAt | Date and time | ◯ | now | 開始日時 |
    | EndAt | Date and time | ◯ | now | 終了日時 |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    - **parent**：Dir_Org **(*)** → **(1)** Dir_Org — 親組織（任意）。
- インデックス
    - OrgCode
- 削除時
    
    ディレクトリ同期で上書き/無効化
    
- 権限
    - **Operator / Admin / Auditor**：閲覧可

### DirRole（ロール）

- 目的：ディレクトリロールのキャッシュ。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | RoleCode | String(40) | ◯ |  | ロールコード（ユニーク） |
    | Name | String(80) | ◯ |  | 名称 |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    
    （なし：メンバーは取り込み/計算で解決）
    
- インデックス
    - RoleCode
- 削除時
    
    未使用であれば削除可
    
- 権限
    - **Operator / Admin / Auditor**：閲覧可

### DirOrgRoleApprove（組織別承認役職）

- 目的：組織別承認役職。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | OrgRoleApproveCode | String(200) | ◯ |  | コード（ユニーク） |
    | Level | Integer | ◯ | 0 | 階層 |
    | PriorityUse | Integer | ◯ | 0 | 役職の優先順 |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    
    - **org**：DirOrgRoleApprove **(*)** → **(1)** DirOrg — 親組織。
    - **role**：DirOrgRoleApprove **(*)** → **(1)** DirRole — 親ロール。
    
- インデックス
    - RoleCode
- 削除時
    
    未使用であれば削除可
    
- 権限
    - **Operator / Admin / Auditor**：閲覧可



### DirMemberShip（組織、従業員、役職の紐づけ）

- 目的：組織、従業員、役職の紐づけ。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | MemberShipCode | String(30) | ◯ |  | コード（ユニーク） |
    | StartAt | Date and time | ◯ |  | 所属開始日 |
    | EndAt | Date and time |  |  | 所属完了日（継続中ならEmpty） |
    | IsPrimary | Boolean | ◯ | false | TRUE:主となる所属組織 |
    | Note | String(500) |  |  | 異動理由、削除理由など |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    
    - **org**：DirMemberShip **(*)** → **(1)** DirOrg — 親組織。
    - **person**：DirMemberShip **(*)** → **(1)** DirPerson — 親人。
    - **role**：DirMemberShip **(*)** → **(1)** DirRole — 親ロール。
    
- インデックス
    - RoleCode
- 削除時
    
    未使用であれば削除可
    
- 権限
    - **Operator / Admin / Auditor**：閲覧可




### DirDelegation（代理設定）

- 目的：期間内の代理承認者設定。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | FromPersonId | String(64) | ◯ |  | 委任元 |
    | ToPersonId | String(64) | ◯ |  | 委任先 |
    | ValidFrom | Date and Time | ◯ |  | 有効開始 |
    | ValidTo | Date and Time | ◯ |  | 有効終了 |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    
    （現状 FK なし：必要に応じ `Dir_Person` へ FK 化可）
    
- インデックス
    - FromPersonId, ValidFrom, ValidTo（複合）
- 削除時
    - 期間外は自動失効
    - 運用者/管理者が手動削除可
- 権限
    - **Operator / Admin**：閲覧・編集可
    - **Auditor**：閲覧可

## WF_Integration（後続連携/非同期・DLQ）

### QueueJob（ジョブ）

- 目的：後続連携・重処理の非同期実行（DLQを含む）。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | JobType | JobType | ◯ | AfterFinal | ジョブ種別 |
    | Status | JobStatus | ◯ | Pending | 状態 |
    | PayloadJson | String(8000) | ◯ | {} | 入出力スナップショット |
    | Attempts | Integer | ◯ | 0 | 試行回数 |
    | MaxAttempts | Integer | ◯ | 3 | 最大試行 |
    | NextRunAt | Date and time | ◯ | now | 次回実行時刻 |
    | LastError | String(1000) |  |  | 最終エラー |
    | CorrelationId | String(64) |  |  | 相関ID |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    - **request**：QueueJob **(*)** → **(1)** Request — 対象申請（任意）。
- インデックス
    - Status, NextRunAt（複合）
- 削除時
    - 完了ジョブは削除可（子ログはカスケード削除）
- 権限
    - **Operator**：閲覧・再実行など運用更新可
    - **Admin**：閲覧・編集可
    - **Auditor**：閲覧可

### QueueJobLog（ジョブログ）

- 目的：ジョブの状態推移とメッセージ。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | Status | JobStatus | ◯ |  | 状態 |
    | Message | String(1000) |  |  | メッセージ |
    | LoggedAt | Date and time | ◯ | now | 記録時刻 |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    - **job**：QueueJobLog **(*)** → **(1)** QueueJob — 親ジョブ。[必須]
- インデックス
    - LoggedAt
- 削除時
    - 親ジョブ削除でカスケード
- 権限
    - **Operator / Admin / Auditor**：閲覧可

## WF_Config（フィーチャーフラグ／環境設定）

### FeatureFlag（フィーチャーフラグ）

- 目的：機能の段階公開・切替を制御。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | Code | String(40) | ◯ |  | フラグコード（ユニーク） |
    | Enabled | Boolean | ◯ | false | 有効/無効 |
    | Description | String(200) |  |  | 説明 |
    | FeatureFlagOwner | String(80) |  |  | 責任者 |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    
    （なし）
    
- インデックス
    - Code
- 削除時
    - 削除可（切替履歴は監査ログで保持）
- 権限
    - **Operator**：閲覧可
    - **Admin**：閲覧・編集可
    - **Auditor**：閲覧可

### AppConfig（アプリ設定）

- 目的：環境差分・秘匿値の管理。
- フィールド
    
    
    | フィールド | 型 | 必須 | 既定値 | 説明 |
    | --- | --- | --- | --- | --- |
    | Key | String(60) | ◯ |  | 設定キー（ユニーク） |
    | Value | String(8000) | ◯ |  | 設定値（必要に応じ暗号化） |
    | Environment | String(20) |  | default | 環境名 |
    | IsSecret | Boolean | ◯ | false | 機密フラグ |
    | IsArchived | Boolean | ◯ | false | アーカイブフラグ |
- アソシエーション
    
    （なし）
    
- インデックス
    - Key
- 削除時
    
    削除可（秘匿値は暗号化で運用）
    
- 権限
    - **Operator**：閲覧可
    - **Admin**：閲覧・編集可
    - **Auditor**：閲覧可
