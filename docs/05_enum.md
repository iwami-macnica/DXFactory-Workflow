# Enum（列挙型）一覧

## RequestState（申請の状態）

- 目的：Request のライフサイクルを表す主状態
- 使用箇所：Request.State（既定値：Draft）
- 値
    
    
    | 値 | キャプション | 説明 |
    | --- | --- | --- |
    | Draft | 下書き | 編集中の状態。送信前。 |
    | Submitted | 申請中 | 承認待ちの状態。タスク発行済み。 |
    | Approved | 承認済み | 最終承認が完了しクローズした状態。 |
    | Rejected | 却下 | 承認過程で否決され終了した状態。 |
    | OnHold | 保留 | 一時停止中の状態。再開で申請中へ戻る。 |
    | Withdrawn | 取下げ | 申請者が取り下げて終了した状態。 |
- 遷移
    
    ```mermaid
    stateDiagram-v2
    [*] --> Draft
    Draft --> Submitted: Submit
    Submitted --> Approved: Final Approve
    Submitted --> Rejected: Reject
    Submitted --> OnHold: Hold
    OnHold --> Submitted: Resume
    Submitted --> Withdrawn: Withdraw (by requester)
    Approved --> [*]
    Rejected --> [*]
    Withdrawn --> [*]
    
    ```
    
- 実装メモ
    - 送信時 `submittedAt` を必須化。`Approval(action=Submit)` を記録。
    - 終了系（Approved/Rejected/Withdrawn）は通常 UI 編集不可（Operator 例外あり）。

## ApprovalAction（履歴アクション）

- 目的：`Approval` の操作種類（監査表示 / 監査検索）
- 使用箇所：`Approval.action`
- 値
    
    
    | 値 | キャプション | 説明 |
    | --- | --- | --- |
    | Submit | 提出 | 申請を提出した操作。 |
    | Approve | 承認 | 対象を承認した操作。 |
    | Reject | 却下 | 対象を否決した操作。 |
    | Hold | 保留 | 承認判断を一時保留にした操作。 |
    | Withdraw | 取下げ | 申請者が申請を取り下げた操作。 |
    | Resubmit | 再申請 | 差戻し等を経て再提出した操作。 |
- 実装メモ
    - `actionAt` は保存時に現在時刻デフォルト。
    - `Reject/Hold` は `comment` 必須推奨。

## TaskStatus（タスク状態）

- 目的：承認待ち ToDo の進行状態
- 使用箇所：`WfTask.status`（既定値：`Waiting`）
- 値
    
    
    | 値 | キャプション | 説明 |
    | --- | --- | --- |
    | Waiting | 待ち | 未処理のタスク。担当者の対応待ち。 |
    | Done | 完了 | 対応が完了したタスク（承認/却下等）。 |
    | Canceled | 取消 | 経路上のスキップや打ち切りで無効化。 |
- 遷移
    
    ```mermaid
    stateDiagram-v2
    [*] --> Waiting
    Waiting --> Done: Action Completed
    Waiting --> Canceled: Skipped/Route Changed
    Done --> [*]
    Canceled --> [*]
    
    ```
    

## StepKind（ステップ種別）

- 目的：ステップの意味（承認／周知）
- 使用箇所：`RouteStep.stepKind`、`RequestStep.stepKind`（既定値：`APPROVAL`）
- 値
    
    
    | 値 | キャプション | 説明 |
    | --- | --- | --- |
    | APPROVAL | 承認ステップ | 権限者の意思決定が必要なステップ。タスクを発行。 |
    | NOTICE | 周知ステップ | 承認不要の通知ステップ。既読や通知のみを行う。 |

## TargetType（対象指定方法）

- 目的：承認者候補の集合の指定方法
- 使用箇所：RouteStep.targetType
- 値
    
    
    | 値 | キャプション | 説明 |
    | --- | --- | --- |
    | PERSON | 個人指定 | 特定の個人を承認候補として指定。 |
    | ORG | 組織指定 | 指定組織のメンバーを対象として指定。 |
    | ORG_MANAGER | 組織の上長 | アンカー組織の n 段上位者を解決して指定。 |
    | ROLE | ロール指定 | 指定ロールに属するメンバーを候補に指定。 |
    | ORG_MEMBERS | 組織メンバー | 指定組織のメンバー全員を候補に指定。 |
    | LOOKUP | 参照先から解決 | 他属性の参照結果から候補を動的に解決。 |
    | MICROFLOW | マイクロフロー | 実装ロジックで候補集合を返して指定。 |

## ApprovalMode（承認モード）

- 目的：候補集合に対する意思決定ルール
- 使用箇所：`RouteStep.approvalMode`、`RequestStep.approvalMode`（既定値：`ANY`）
- 値
    
    
    | 値 | キャプション | 説明 |
    | --- | --- | --- |
    | ANY | いずれか承認 | 候補のうち 1 名の承認で成立。 |
    | ALL | 全員承認 | 候補全員の承認が必要。 |
    | QUORUM | 定足数 | 指定人数（k 人）以上の承認で成立。 |

## SelfApprovalPolicy（自己承認の扱い）

- 目的：候補に申請者本人（または提出者）が含まれる場合の振る舞い
- 使用箇所：`RouteStep.selfApprovalPolicy`（既定値：`SKIP`）
- 値
    
    
    | 値 | キャプション | 説明 |
    | --- | --- | --- |
    | ALLOW | 自己承認可 | 本人が候補に含まれても承認可能。 |
    | SKIP | 自己承認スキップ | 本人にタスクを割り当てず自動スキップ。 |
    | ESCALATE | エスカレート | 本人を除外し上位者へ付け替えて割当。 |

## AttrDataType（属性データ型）

- 目的：ルート条件・フォーム値のデータ型
- 使用箇所：`FormField.dataType`、`RouteAttrDefinition.dataType`
- 値
    
    
    | 値 | キャプション | 説明 |
    | --- | --- | --- |
    | Decimal | 小数 | 金額などの数値型。 |
    | Date | 日付 | 日付・日時型。 |
    | Boolean | 真偽値 | はい/いいえを表す型。 |
    | Text | テキスト | 文字列型。 |
    | Enum | 列挙 | 事前定義のコード値型。 |
- オペレータ適用可否（→ ConditionOperator）
    - Decimal：`EQ, NE, LT, LE, GT, GE, BETWEEN`
    - Date：`EQ(=同日), NE, LT, LE, GT, GE, BETWEEN`（時刻含む場合の丸め方を規約化）
    - Boolean：`EQ, NE, IS_EMPTY/NOT_EMPTY`（空は通常使わない）
    - Text：`EQ, NE, IN, LIKE, IS_EMPTY, NOT_EMPTY`
    - Enum：`EQ, NE, IN`
    

## ConditionOperator（条件演算子）

- 目的：`RuleCondition` の比較演算
- 使用箇所：`RuleCondition.operator`
- 値
    
    
    | 値 | キャプション | 説明 |
    | --- | --- | --- |
    | EQ | ＝ 等しい | 値が等しいことを判定。 |
    | NE | ≠ 等しくない | 値が等しくないことを判定。 |
    | LT | ＜ 未満 | 値が閾値より小さいことを判定。 |
    | LE | ≦ 以下 | 値が閾値以下であることを判定。 |
    | GT | ＞ より大 | 値が閾値より大きいことを判定。 |
    | GE | ≧ 以上 | 値が閾値以上であることを判定。 |
    | BETWEEN | 範囲内 | 値が指定範囲内に含まれることを判定。 |
    | IN | 集合内 | 値が指定集合に含まれることを判定。 |
    | LIKE | 部分一致 | 値が部分一致（ワイルドカード等）することを判定。 |
    | IS_EMPTY | 空 | 値が空（null/空文字）であることを判定。 |
    | NOT_EMPTY | 空でない | 値が空でないことを判定。 |
- 実装メモ
    - 型と演算子の整合は保存時に検証。
    - 金額や日付は比較前に正規化（小数2桁、日付切り上げ/下げ 等）。

## AttrSourceType（属性の解決元）

- 目的：`attrCode` の実体取得方法（どこから値を取るか）
- 使用箇所：`RouteAttrDefinition.sourceType`、`RouteStep.getSourceType`
- 値
    
    
    | 値 | キャプション | 説明 |
    | --- | --- | --- |
    | REQUEST_ATTR | Request属性 | 申請ヘッダ/集計属性など Request 由来で解決。 |
    | FORM_FIELD | フォーム値 | フォーム入力値（FieldValue）から解決。 |
    | CUSTOM | カスタム | 実装ロジックで算出（外部参照/計算等）。 |
- 実装メモ
    - まずは `REQUEST_ATTR`/`FORM_FIELD` を主に使い、複雑なものは `CUSTOM` で Resolver を登録。
    - `RouteAttrDefinition` に `sourcePath`/Resolver MF 名を記載。

## NotificationChannel（通知チャネル）

- 目的：通知の送信先チャネル
- 使用箇所：NotificationTemplate.channel
- 値
    
    
    | 値 | キャプション | 説明 |
    | --- | --- | --- |
    | Email | メール | SMTP/SaaS 経由でメール通知。 |
    | Teams | Teams | Teams 連携での通知。 |
    | Webhook | Webhook | HTTP POST による外部通知。 |

## NotificationEvent（通知イベント）

- 目的：通知を発火する業務イベント
- 使用箇所：`NotificationLog.event`／テンプレの適用条件
- 値
    
    
    | 値 | キャプション | 説明 |
    | --- | --- | --- |
    | OnSubmit | 提出時 | 申請の送信時に発火。 |
    | OnApprove | 承認時 | ステップ承認時に発火。 |
    | OnReject | 却下時 | ステップ却下時に発火。 |
    | OnHold | 保留時 | ステップ保留時に発火。 |
    | OnFinal | 最終承認完了 | 最終承認が完了した時に発火。 |

## JobStatus（ジョブ状態）

- 目的：非同期ジョブの状態
- 使用箇所：`QueueJob.status`、`QueueJobLog.status`（既定値：`Pending`）
- 値
    
    
    | 値 | キャプション | 説明 |
    | --- | --- | --- |
    | Pending | 待機 | 実行待ちのジョブ。 |
    | Processing | 処理中 | 実行中のジョブ。 |
    | Succeeded | 成功 | 正常終了したジョブ。 |
    | Failed | 失敗 | エラーで終了したジョブ（再試行対象）。 |
    | Dead | 保留（DLQ） | 最大試行超過等で隔離されたジョブ。 |
- 遷移
    
    ```mermaid
    stateDiagram-v2
    [*] --> Pending
    Pending --> Processing: Dequeued/Start
    Processing --> Succeeded: Completed
    Processing --> Failed: Error
    Failed --> Processing: Retry
    Failed --> Dead: MaxAttempts Exceeded / Manual Suspend
    Succeeded --> [*]
    Dead --> [*]
    
    ```
    
- 実装メモ
    - `maxAttempts`／`nextRunAt` で再実行制御。`Dead` は人手で再開/破棄。

## JobType（ジョブ種別）

- 目的：QueueJob の機能分類
- 使用箇所：`QueueJob.jobType`（既定値例：`AfterFinal`）
- 値
    
    
    | 値 | キャプション | 説明 |
    | --- | --- | --- |
    | AfterFinal | 最終承認後処理 | ERP/会計など後続連携を実行。 |
    | SyncDirectory | ディレクトリ同期 | 人・組織・ロールのキャッシュ更新。 |
    | CustomHook | カスタムフック | 顧客固有の拡張処理を実行。 |