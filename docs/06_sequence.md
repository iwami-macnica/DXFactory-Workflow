# イベント別シーケンス図



## 購買登録

```mermaid
sequenceDiagram
  participant U as ユーザー
  participant UI as APP_PUR｜購買登録画面
  participant SRV as APP_PUR｜サービス(MF)
  participant DB as APP_PUR｜DB

  %% 画面用データの準備（新規/既存で分岐）
  U->>UI: 画面を開く
  alt 新規
    UI->>SRV: 画面用データを準備（新規）<br/>既定値でVM生成
    SRV-->>UI: 画面VMを返却
  else 既存
    UI->>SRV: 画面用データを準備（既存）<br/>永続を読取→VMに写像
    SRV->>DB: ヘッダ/明細を読取
    DB-->>SRV: 永続データ
    SRV-->>UI: 画面VMを返却
  end

  %% 入力中（即時計算のみ）
  loop 入力中
    U->>UI: ヘッダ/明細を編集
    UI->>UI: 行小計を即時計算<br/>qty×price→amount（非永続）
  end

  %% 保存（単一トランザクション内の段階を明示）
  U->>UI: [保存] クリック
  UI->>SRV: 下書き保存を開始（単一トランザクション）
  SRV->>SRV: 入力検証<br/>必須・型・範囲・行数・一意
  SRV->>SRV: 差分保存<br/>VM→永続へ差分適用（追加/更新/削除）
  SRV->>SRV: 合計再計算<br/>行金額再算出→ヘッダ合計へ反映
  SRV->>DB: コミット<br/>永続反映・版更新
  SRV-->>UI: 保存結果（OK）
```

---

## WFプレビューへ

```mermaid
sequenceDiagram
  participant U as ユーザー
  participant UI as APP_PUR｜購買登録画面
  participant SRV as APP_PUR｜サービス(MF)
  participant SDK as APP_PUR｜SDK
  participant WF as WF｜公開サービス

  U->>UI: [申請（WFプレビュー）] クリック

  UI->>SRV: LoBデータを保存して最新化<br/>冪等保存（下書き）
  UI->>SDK: Draftを用意<br/>externalRef・workflowCode・returnUrl（許可ドメイン）
  SDK->>WF: /api/v1/requests/draft<br/>Draft作成/再利用（冪等）
  WF-->>SDK: requestId

  UI->>SRV: ヘッダをKV化<br/>fieldCode→value の配列
  SRV-->>UI: headerKVs
  UI->>SDK: ヘッダを同期<br/>FieldValue upsert（空は削除）
  SDK->>WF: /api/v1/requests/{requestId}/header
  WF-->>SDK: upsert結果

  UI->>SRV: 明細をDTO化<br/>sectionCode+seq+cells[fieldCode,value]
  SRV-->>UI: lineDTOs
  UI->>SDK: 明細を同期<br/>LineRow/FieldValueLine 差分適用
  SDK->>WF: /api/v1/requests/{requestId}/lines
  WF-->>SDK: 行の追加/更新/削除件数

  UI->>SDK: プレビュー画面URL取得<br/>mode=view（参照表示）
  SDK->>WF: /api/v1/requests/{requestId}/deeplink?mode=view
  WF-->>SDK: previewUrl
  SDK-->>UI: previewUrl
  UI-->>U: 同タブで遷移<br/>WFプレビュー表示
```

---

## 申請の送信（Submit）

```mermaid
sequenceDiagram
  participant U as ユーザー
  participant UI as WF｜申請画面（プレビュー）
  participant Core as WF_Core｜申請オーケストレーション
  participant Forms as WF_Forms｜式評価・検証
  participant Route as WF_Route｜ルート評価
  participant Dir as WF_Dir｜人・組織・代理解決
  participant Task as WF_Task｜タスク生成
  participant Admin as WF_Admin｜採番
  participant Notify as WF_Notify｜通知
  participant Intg as WF_Integration｜後続ジョブ

  U->>UI: [申請を送信] クリック
  UI->>Core: 送信を開始<br/>対象Requestをロード／単一トランザクション開始
  Core->>Core: 状態ガードを確認<br/>Draftのみ可・二重送信防止

  Core->>Forms: 入力の最終検証を実行<br/>必須／型／可視・必須式の評価（ヘッダ・明細）
  alt 検証NG
    Forms-->>Core: エラー配列（フィールド単位）
    Core-->>UI: 送信失敗を返却<br/>検証エラーを表示
  else 検証OK
    Forms-->>Core: 検証OK

    Core->>Core: 金額等を再計算して確定<br/>明細→合計をRequestへ反映
    Core->>Core: 使用テンプレ版を固定<br/>未設定ならFormTemplate*Usedを確定保存

    Core->>Route: ルートを評価<br/>優先順にルール判定（first‑match）
    Route->>Dir: 承認候補を解決<br/>ORG_MANAGER_n／ROLE／PERSON／代理／自己承認ポリシ
    Dir-->>Route: 候補者集合を返却
    Route-->>Core: 評価結果を返却<br/>採用ルート・一致ルール・解決済ステップ

    alt ルート／承認者が見つからない
      Core-->>UI: 送信失敗を返却<br/>NoApprover（Fallbackなし等）
    else ルート決定
      Core->>Core: ステップをマテリアライズ<br/>RequestStepを順次生成／最初をActive化
      Core->>Core: ルート採用を記録<br/>RouteResolutionを作成

      Core->>Admin: 採番を実行（必要時のみ）<br/>requestNoを付与
      Admin-->>Core: 採番結果

      Core->>Task: 最初のActiveステップにタスク生成<br/>割当（ANY/ALL/QUORUMを反映）
      Task-->>Core: 生成タスクのID群

      Core->>Core: 操作履歴を記録<br/>Approval（Submit）を追加
      Core->>Core: 状態遷移を実行<br/>Draft → Submitted（submittedAt設定）

      par 通知を送信
        Core->>Notify: OnSubmit通知を発火<br/>宛先解決・送信・ログ記録
      and 後続ジョブを投入（任意）
        Core->>Intg: AfterSubmit等をキュー投入<br/>非同期処理・DLQ対応
      end

      Core-->>UI: 送信成功を返却<br/>次URL（Inbox or returnUrl）
    end
  end
```

---

## 承認（Approve）

```mermaid
sequenceDiagram
autonumber
participant WF_UI as WF_UI（承認画面）
participant WF_Core as WF_Core（承認処理／ステップ進行）
participant WF_Dir as WF_Dir（人・組織・代理解決）
participant WF_Notify as WF_Notify（通知）

WF_UI->>WF_Core: 承認する（コメント任意）
activate WF_Core
WF_Core->>WF_Dir: 承認者の解決（代理・自己承認ポリシ適用）
WF_Dir-->>WF_Core: 実行者の確定（代理なら代理フラグ）
WF_Core->>WF_Core: 履歴を記録・タスクを完了
WF_Core->>WF_Core: ステップ完了判定（いずれか/全員/定足数）
alt 未完了（まだ残タスクあり）
  WF_Core-->>WF_UI: 承認処理のみ完了（次タスクなし）
else 完了
  WF_Core->>WF_Core: 次のステップを展開・承認者を割当
end
WF_Core->>WF_Notify: 承認通知を送信（申請者/次承認者）
deactivate WF_Core
```

---

## 差戻し → 再申請（Reject & Resubmit）

```mermaid
sequenceDiagram
autonumber
participant WF_UI as WF_UI（承認画面）
participant WF_Core as WF_Core（差戻し処理）
participant WF_Notify as WF_Notify（通知）
participant APP_PUR as APP_PUR（申請者の修正・再申請）
participant WF_Route as WF_Route（ルート判定）

WF_UI->>WF_Core: 差戻す（コメント必須）
activate WF_Core
WF_Core->>WF_Core: 履歴を記録（差戻し）・同ステップ残タスクを取消
WF_Core->>WF_Core: 申請の状態=差戻し に変更
WF_Core->>WF_Notify: 差戻し通知を送信（申請者/関係者）
deactivate WF_Core

note over APP_PUR: 申請者が内容を修正
APP_PUR->>WF_Core: 再申請する
activate WF_Core
WF_Core->>WF_Core: 再検証して保存（状態=申請中）
WF_Core->>WF_Route: ルートを再判定
WF_Route-->>WF_Core: 採用ルート
WF_Core->>WF_Core: 初回タスクを再生成
WF_Core->>WF_Notify: 再申請の通知を送信
deactivate WF_Core
```

---

## 保留（Hold）

```mermaid
sequenceDiagram
autonumber
participant WF_UI as WF_UI（承認画面）
participant WF_Core as WF_Core（保留処理）
participant WF_Notify as WF_Notify（通知）

WF_UI->>WF_Core: 保留にする（コメント任意）
activate WF_Core
WF_Core->>WF_Core: タスクに保留フラグを設定（ステップは継続）
WF_Core->>WF_Notify: 保留通知を送信（申請者/他承認者）
deactivate WF_Core

note over WF_UI: 他の承認者は処理可能（非ブロッキング）
```

---

## 取下げ（Withdraw）

```mermaid
sequenceDiagram
autonumber
participant WF_UI as WF_UI（申請画面）
participant WF_Core as WF_Core（取下げ処理）
participant WF_Notify as WF_Notify（通知）

WF_UI->>WF_Core: 取下げる（理由任意）
activate WF_Core
WF_Core->>WF_Core: 既承認が無いかを確認
alt 誰か承認済み
  WF_Core-->>WF_UI: 取下げ不可エラーを返す
else 未承認
  WF_Core->>WF_Core: 未処理タスクを取消・状態=取下げ
  WF_Core->>WF_Notify: 取下げ通知を送信（関係者）
  WF_Core-->>WF_UI: 取下げ完了を返す
end
deactivate WF_Core
```

---

## 最終承認 → 通知 → 後続処理（Finalize + Notify + AfterJob）

```mermaid
sequenceDiagram
autonumber
participant WF_Core as WF_Core（最終確定）
participant WF_Notify as WF_Notify（通知）
participant WF_Integration as WF_Integration（後続連携ジョブ）

WF_Core->>WF_Core: 全ステップ完了を検知
activate WF_Core
WF_Core->>WF_Core: 申請を最終承認に確定・スナップショット保存
WF_Core->>WF_Notify: 最終承認通知を送信（申請者/関係者）
WF_Core->>WF_Integration: 後続ジョブを起票（AfterFinal）
deactivate WF_Core
WF_Integration-->>WF_Core: ジョブIDを返す（非同期で処理）
```