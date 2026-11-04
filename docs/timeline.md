# 時系列記録：Andrej Karpathy

Andrej Karpathy の AI に関する投稿・発言・出来事を、日付順（古いものから新しいものへ）に記録する台帳。本調査と月次追跡・前方キャッチアップでここへ追記していく。

## 記録形式

各項目は次の形で書く。

```markdown
### YYYY-MM-DD: <出来事／発言の短い見出し>

- 要約: <何が起きたか・何を言ったかを日本語で簡潔に>
- 原文引用: "<本人の言葉の短い引用（原語のまま）>"（引用できない場合は「引用なし」とし、理由を書く）
- 情報源: <data/sources.json の id>（複数可）
- 出所の確かさ: 高／中／低（根拠を一言添える）
- 内容の裏付け: あり（裏付けの情報源 id）／なし／対象外（発言の存在自体が主題の場合など）
- 主張の状態: 新規／再確認された／改訂された／触れられていない（対象の主張が既出の場合に使う）
- メモ: <文脈、未確認点、関連する未解決の問い（docs/open-questions.md の id）など>
```

規則:

- 日付はユーザーの現地時間（Asia/Tokyo）の日付。時刻まで書く場合は ISO 8601 形式でタイムゾーンのオフセットを必ず付ける（日付・時刻規則の正は muse-workspace README「ファイル名と配置」であり、ここには複写しない）。
- 情報源は `data/sources.json` に登録済みのものだけを使う。新しい情報源が要るときは先に登録する。
- 格付け3の情報源だけを根拠に項目を作らない。手がかりとして使った場合は、一次情報で確認できるまで「内容の裏付け: なし」とし、その旨をメモに残す。
- 記録単位は5要素（内容、日時、出所＝情報源 id、参照先リンク、裏付け状態）を必須とする。参照先リンクは情報源エントリの URL と、項目が依拠する個別資料の URL で示す。
- 動画については README の動画の格付けに従う。第三者アップロードで音声確認をした場合は、編集・完全性・イベント特定の留保をメモに必ず書く。
- 数字や固有名詞は情報源の表記のまま写し、食い違いがあれば両方を記録して未解決の問いに送る（勝手に丸めない）。

## 記録

### 2015-2017: OpenAI の創設メンバーとして在籍

- 要約: 公式サイトの経歴では、2015-2017 に OpenAI の研究科学者かつ創設メンバーだったと本人が記している。
- 原文引用: "I was a research scientist and a founding member at OpenAI."
- 情報源: karpathy-ai
- 出所の確かさ: 高（本人の公式サイトの経歴記述）
- 内容の裏付け: なし（在籍の独立裏付けは次チャンク以降で会社側・媒体の記録と照合する）
- 主張の状態: 新規
- メモ: 期間の表記は公式サイトの見出し（2015 - 2017）による。参照先: https://karpathy.ai/

### 2017-2022: Tesla の Director of AI として Autopilot のコンピュータビジョンチームを率いた

- 要約: 公式サイトの経歴では、2017-2022 に Tesla の Director of AI として Autopilot のコンピュータビジョンチームを率い、社内データラベリング、神経網の訓練、カスタム推論チップへの展開を担当したと本人が記している。
- 原文引用: "I was the Director of AI at Tesla, where I led the computer vision team of Tesla Autopilot"
- 情報源: karpathy-ai
- 出所の確かさ: 高（本人の公式サイトの経歴記述）
- 内容の裏付け: なし（同上）
- 主張の状態: 新規
- メモ: 参照先: https://karpathy.ai/

### 2023-2024: OpenAI へ復帰し、midtraining と合成データ生成の新チームを構築

- 要約: 公式サイトの冒頭では、OpenAI へ戻り、midtraining と合成データ生成に取り組む新しいチームを作ったと本人が記している（見出しの期間表記は 2023 - 2024）。
- 原文引用: "I came back to OpenAI where I built a new team working on midtraining and synthetic data generation."
- 情報源: karpathy-ai
- 出所の確かさ: 高（本人の公式サイトの記述）
- 内容の裏付け: なし
- 主張の状態: 新規
- メモ: 退任の時期と経緯の一次確認は未了。参照先: https://karpathy.ai/

### 2024-05-27: LLM101n のリポジトリを公開

- 要約: GitHub に LLM101n のリポジトリを作成した（2026-11-04 時点でスター 37,481）。Eureka Labs の最初の製品とされる学部課程の受け皿。
- 原文引用: "LLM101n: Let's build a Storyteller"（リポジトリの説明文）
- 情報源: github-karpathy-llm101n
- 出所の確かさ: 高（GitHub のプラットフォームメタデータ）
- 内容の裏付け: あり（eurekalabs-site が LLM101n を最初の製品と明記）
- 主張の状態: 新規
- メモ: リポジトリの現在の状態（アーカイブか否か等）は oq-002。参照先: https://github.com/karpathy/LLM101n

### 2024-07-16: Eureka Labs の設立を発表した

- 要約: AI ネイティブな新しい学校を作る会社 Eureka Labs の設立を発表した。教師が教材を設計し、AI 指導助手が学生を導くことで学習体験を広げる構想で、最初の製品は学部の AI 課程 LLM101n とされた。
- 原文引用: "We are Eureka Labs and we are building a new kind of school that is AI native."
- 情報源: eurekalabs-site
- 出所の確かさ: 高（公式サイトの発表文。日付は同ページの表記 July 16, 2024）
- 内容の裏付け: なし（発表された構想の実現状況は oq-002）
- 主張の状態: 新規
- メモ: 発表と同日に本人の X でも発表があったとされるが、X 側の一次確認は X チャンクで行う。参照先: https://eurekalabs.ai/

### 2025-10-13: nanochat を公開した

- 要約: GitHub に nanochat を作成した（2026-11-04 時点でスター 60,231）。説明文は「100ドルで買える最良の ChatGPT」。
- 原文引用: "The best ChatGPT that $100 can buy."（リポジトリの説明文）
- 情報源: github-karpathy-nanochat
- 出所の確かさ: 高（GitHub のプラットフォームメタデータ）
- 内容の裏付け: 対象外（リポジトリ自体のメタデータと記述）
- 主張の状態: 新規
- メモ: LLM101n との関係（到達点という位置づけ）の一次確認は oq-002。参照先: https://github.com/karpathy/nanochat

### 2026-03-06: autoresearch を公開した

- 要約: GitHub に autoresearch を作成した（2026-11-04 時点でスター 99,212、本人のリポジトリで最大）。説明文によれば、単一 GPU 上の nanochat 訓練について AI エージェントが自動で研究を回す仕組み。
- 原文引用: "AI agents running research on single-GPU nanochat training automatically"（リポジトリの説明文）
- 情報源: github-karpathy-autoresearch
- 出所の確かさ: 高（GitHub のプラットフォームメタデータ）
- 内容の裏付け: 対象外（リポジトリ自体のメタデータと記述）
- 主張の状態: 新規
- メモ: 本人の位置づけ（X やブログでの説明）の一次確認は次チャンク以降。参照先: https://github.com/karpathy/autoresearch
