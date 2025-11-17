# ChatPromptBuilder 解説

Sales AI の回答は **ChatPromptBuilder** を通じて生成されるプロンプトに依存します。本ドキュメントでは、コードを追う前に全体像・主要メソッド・拡張ポイントを理解できるよう整理します。

## 1. 役割と入力

`ChatPromptBuilder.build(chat:, messages: nil, query: nil, logger: Rails.logger)` は以下を受け取り、LLM へ渡す `[{role:, content:}, …]` 配列を返します。

| 引数 | 意味 |
| --- | --- |
| `chat` | 対象チャット。製品・先輩営業の紐づき情報を参照 |
| `messages` | チャットの履歴（省略時は `chat.messages`） |
| `query` | 直近ユーザー質問。省略時は履歴から自動検出 |
| `logger` | 任意のロガー |

返却値は `system` 2件 + `user` 1件の3メッセージで構成されます。例外発生時や必須情報欠損時は `Message.for_openai(messages)` を返し、従来のプロンプトにフォールバックします。

## 2. ビルドフロー

1. **最新ユーザー質問の検出**  
   `detect_latest_user_query` で履歴末尾から user ロールを抽出し、`query` が空なら差し替え。

2. **意図判定（Intent Classification）**  
   - まずキーワードベースの `rule_based_intent` で「価格」「契約」などの語句を検出。  
   - ヒットなしの場合は `IntentClassifier.call` を呼び出し LLM で補完。  
   インテントは `:product` or `:general`。

3. **コンテキスト取得**  
   - `needs_product_context?` が真 && 製品紐づきあり -> `ProductContextFetcher` で Gemini File Search から RAG 結果を取得・要約。  
   - `needs_expert_context?` が真（先輩営業が設定されている） -> `ExpertContextFetcher` で Expert RAG からトーク断片を bullet 化。

4. **ログ出力**  
   `log_prompt_metrics` で「インテント」「RAG 取得有無」「使用したソースID」などを JSON で INFO ログに残す。

5. **プロンプト構築**  
   - `base_system_prompt`：Sales AI の人格と回答方針。  
   - `context_message`：`## Product Knowledge` / `## Expert Advice (氏名)` / `## 会話履歴` / 最新相談 / 回答指針 を1つの system メッセージとして結合。  
   - 最後にユーザー質問 (`query`) を user ロールで追加。

## 3. 履歴整形

- `history_messages` は最新ユーザーメッセージを除いた配列。  
- `formatted_history` では直近10件を `User:` `Sales AI:` ラベル付きで連結。履歴ゼロの場合は `HISTORY_PLACEHOLDER` を挿入。  
- インテント判定用には直近5件を `role: text` 形式で渡し、過剰なトークン消費を抑制しています。

## 4. ProductContextFetcher

| ステップ | 内容 |
| --- | --- |
| RAG 実行 | `product.query_gemini_rag(query)` を呼び出し JSON レスポンスを取得 |
| テキスト抽出 | RAG レスポンスの `candidates[].content.parts[].text` を連結 |
| 要約 | 段落単位で最大5件を bullet 化 (`PRODUCT_BULLET_LIMIT`, `PRODUCT_BULLET_TRUNCATE`) |
| ソースID | `groundingMetadata.groundingChunks[].id` などから一意な ID を収集 |

取得失敗時は WARN ログを残し、 `{text: nil, sources: []}` を返します。

## 5. ExpertContextFetcher

`ExpertRag.fetch(sales_expert:, query:, limit:)` で得たヒットを bullet 化します。

- `EXPERT_BULLET_LIMIT` / `EXPERT_BULLET_TRUNCATE` に従い 1件あたり最大240文字に圧縮。  
- ソースは `chunk#<id>` としてプレースホルダを付与。  
- 常に `name:` を含めることで `context_message` で「Expert Advice (田中先輩)」のように表示されます。

## 6. エラーハンドリング / フォールバック

- `build` 全体は `rescue StandardError` で囲われており、例外時はログを出し `Message.for_openai(messages)` を返す。  
- Intent 判定・RAG 取得など個々の処理も `rescue` を持ち、警告ログを残して「コンテキストなし」の状態で続行します。  
- 必須情報欠如（チャット or メッセージ or query が空）の場合もフォールバックを返し既存 UI との互換性を確保。

## 7. 拡張のヒント

- **インテント種別の追加**  
  `INTENT_GENERAL`/`INTENT_PRODUCT` の enum と `needs_*_context?` を増やすことで、FAQ やサポート文脈などにも対応可能。
- **回答ガイドラインの変更**  
  `context_message` の末尾にある「回答指針」ブロックを調整すると、アウトプットトーンを容易に変えられる。
- **計測高度化**  
  `log_prompt_metrics` を Datadog などに送ることで、RAG ヒット率や失敗率をモニタリングできる。

## 8. 参考

- `docs/design_1.md` / `docs/design_2.md`：初期設計メモ。  
- `test/services/chat_prompt_builder_test.rb`：意図やコンテキストのユニットテスト。  
- `app/services/chats/streaming_response_service.rb`：実際に `ChatPromptBuilder.build` が呼ばれる箇所。

このドキュメントをベースにコードを読むと、どの入力がどのセクションに反映されるか俯瞰しやすくなります。
