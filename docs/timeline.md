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

### 2011-04-27: CIFAR-10 を自ら分類し、人間の精度は約94%と実測した

- 要約: 初期のブログ記事。CIFAR-10 の画像を自ら分類する実験を行い、人間の精度は約94%（400画像）と記録した。あわせて、当時の小規模データセットではモデル評価の解像度が不足するという観察を残した。
- 原文引用: "CIFAR-10 human accuracy is approximately 94%"
- 情報源: blog-ghio-cifar10
- 出所の確かさ: 高（本人のブログの一次記録）
- 内容の裏付け: なし（本人の実測報告。独立裏付けは主張監査 c-009）
- 主張の状態: 新規
- メモ: 後の2015年の追記で、当時の予測（人間の精度が事実上の上限になる）が外れたことを本人が認めている（主張の状態の変化は主張監査で追う）。参照先: https://karpathy.github.io/2011/04/27/manually-classifying-cifar10/
### 2011: UBC で修士論文『Staged Learning of Agile Motor Skills』を提出した

- 要約: University of British Columbia の修士論文。指導教員 Michiel van de Panne の下で、物理シミュレーション上のキャラクターの運動技能を段階的に学習させる手法を扱った。本人の研究歴の出発点であり、翌年の Curriculum Learning for Motor Skills（AI 2012）がその中核章に相当する。
- 原文引用: 引用なし（学位論文の書誌的事実の記録であり、本人の発言の引用ではない）
- 情報源: paper-msc-thesis-2011
- 出所の確かさ: 中（学位論文リポジトリの DOI 記録と、UBC 図書館を引く二次資料の一致でタイトルを確認した。リポジトリの目録表示自体はボット検証のため未確認）
- 内容の裏付け: 対象外（経歴の節目そのものの記録）
- 主張の状態: 新規
- メモ: 提出の月日は未確認。書誌の詳細は台帳 data/papers-ledger.jsonl に記録。参照先: https://doi.org/10.14288/1.0051435
### 2012-10-22: 『コンピュータビジョンと AI は本当に、本当に遠い』とした見立てを書いた

- 要約: 場面理解には物体の物理・機能・他者の意図など膨大な事前知識が要ることを例示し、当時の CV と AI は課題に対して程遠いとした初期の見立て。
- 原文引用: "we are really, really far away"
- 情報源: blog-ghio-state-of-cv
- 出所の確かさ: 高（本人のブログの一次記録）
- 内容の裏付け: 対象外（見立ての表明自体が主題）
- 主張の状態: 新規
- メモ: 身体性と構造化された経験の必要性を示唆する記述を含む。参照先: https://karpathy.github.io/2012/10/22/state-of-computer-vision/
### 2014-07-03: 教師なし特徴学習への懐疑と、大規模教師あり学習への転回を記した

- 要約: Google でのインターンから Stanford 博士課程までの回顧。物体認識の教師なし事前学習に懐疑的になり、『ラベルなしで学ぶのではなく、すべてのラベルから学ぶ』方向への転回を記した。
- 原文引用: "Instead of learning powerful features with no labels, we might end up learning them from ALL the labels"
- 情報源: blog-ghio-feature-learning
- 出所の確かさ: 高（本人のブログの一次記録）
- 内容の裏付け: なし（自伝的記述と見立て）
- 主張の状態: 新規
- メモ: AlexNet の登場を転換点として位置づけている。参照先: https://karpathy.github.io/2014/07/03/feature-learning-escapades/
### 2014-09-02: ImageNet で ConvNet と競い、人間の誤り率5.1%を計測した

- 要約: ILSVRC 2014 の検証データで自らラベリングに挑み、人間の誤り率（top-5）5.1%に対し GoogLeNet は6.7〜6.8%だったと計測した。モデルの弱点（小さい物体・テクスチャ・抽象表現）と人間の弱点（細粒度認識）の対比も記録した。
- 原文引用: "My error turned out to be 5.1%, compared to GoogLeNet error of 6.8%"
- 情報源: blog-ghio-competing-convnet
- 出所の確かさ: 高（本人のブログの一次記録）
- 内容の裏付け: なし（本人の実測報告。独立裏付けは主張監査 c-010）
- 主張の状態: 新規
- メモ: 参照先: https://karpathy.github.io/2014/09/02/what-i-learned-from-competing-against-a-convnet-on-imagenet/
### 2015-2017: OpenAI の創設メンバーとして在籍

- 要約: 公式サイトの経歴では、2015-2017 に OpenAI の研究科学者かつ創設メンバーだったと本人が記している。
- 原文引用: "I was a research scientist and a founding member at OpenAI."
- 情報源: karpathy-ai、gizmodo-karpathy-leaves-openai-2024
- 出所の確かさ: 高（本人の公式サイトの経歴記述）
- 内容の裏付け: あり（創設メンバーであることは Gizmodo・VentureBeat 等の媒体が一貫して記述し、2017年に Tesla へ移籍した点も媒体の記述と整合する。2026-11-04 の精査（第8チャンク）で照合し、主張監査 c-001 を独立裏付けありへ更新）
- 主張の状態: 新規
- メモ: 期間の表記は公式サイトの見出し（2015 - 2017）による。参照先: https://karpathy.ai/
### 2015-05-21: 『The Unreasonable Effectiveness of RNNs』を公開した

- 要約: 文字レベル RNN 言語モデル（char-rnn を同時公開）の多様な生成例を示し、RNN の訓練は『プログラムの最適化』にあたると位置づけた代表記事。
- 原文引用: "If training vanilla neural nets is optimization over functions, training recurrent nets is optimization over programs."
- 情報源: blog-ghio-rnn-effectiveness
- 出所の確かさ: 高（本人のブログの一次記録）
- 内容の裏付け: 対象外（実験の提示と見立てが主題）
- 主張の状態: 新規
- メモ: 参照先: https://karpathy.github.io/2015/05/21/rnn-effectiveness/ 、コード: https://github.com/karpathy/char-rnn
### 2015-10-25: 200万枚の selfie で ConvNet を訓練し、『良い selfie』の特徴を分析した

- 要約: 200万枚の selfie を140Mパラメータの ConvNet で良し悪し分類（検証精度60%）し、顔の画角・額の写り方などの特徴を分析した実験記事。AlexNet 以後の ConvNet 普及の回想も含む。
- 原文引用: "ConvNets are a very powerful hammer, and Computer Vision problems are very nails."
- 情報源: blog-ghio-selfie
- 出所の確かさ: 高（本人のブログの一次記録）
- 内容の裏付け: なし（本人の実験報告）
- 主張の状態: 新規
- メモ: 参照先: https://karpathy.github.io/2015/10/25/selfie/
### 2015-11-14: 短編小説『A Cognitive Discontinuity』を公開した

- 要約: 教師あり学習のスケーリングを外挿した近未来を描く短編小説の第1作（フィクション）。本人の AI の将来像の素材として記録する。
- 原文引用: 引用なし（フィクションであり、主張の引用としては扱わない）
- 情報源: blog-ghio-cognitive-discontinuity
- 出所の確かさ: 高（本人のブログの一次記録）
- 内容の裏付け: 対象外（フィクション）
- 主張の状態: 新規
- メモ: 参照先: https://karpathy.github.io/2015/11/14/ai/
### 2016: Stanford で博士論文『Connecting Images and Natural Language』を提出した

- 要約: Stanford University の博士論文。指導教員 Fei-Fei Li の下で、画像と自然言語の接続（画像と文の双方向の対応付けと、画像説明文の生成）を主題とし、CVPR 2015 の Deep Visual-Semantic Alignments 等の博士課程の研究を束ねた学位論文である。
- 原文引用: 引用なし（学位論文の書誌的事実の記録であり、本人の発言の引用ではない）
- 情報源: paper-phd-thesis-2016
- 出所の確かさ: 高（本人の公式サイト karpathy.ai が "PhD thesis" と明記し、Stanford 図書館目録にも登録がある）
- 内容の裏付け: 対象外（経歴の節目そのものの記録）
- 主張の状態: 新規
- メモ: 提出の月日は未確認。karpathy.ai の経歴欄は博士課程の期間を 2011–2015 と区切るが、学位論文自体は 2016 の登録である。書誌の詳細は台帳 data/papers-ledger.jsonl に記録。参照先: https://cs.stanford.edu/people/karpathy/main.pdf
### 2016-05-31: 方策勾配を Pong で解説し、進歩の主因は計算・データ・基盤だとした

- 要約: 『Deep Reinforcement Learning: Pong from Pixels』。ピクセル入力から Pong を学習する方策勾配を130行の Python で解説し、AI の進歩の駆動要因は新しいアイデアよりも計算・データ・基盤のスケールだとした。DeepMind でのインターンと OpenAI Gym の設計への関与にも言及。
- 原文引用: "Policy Gradients: Run a policy for a while. See what actions led to high rewards. Increase their probability."
- 情報源: blog-ghio-rl-pong
- 出所の確かさ: 高（本人のブログの一次記録）
- 内容の裏付け: 対象外（解説と見立てが主題）
- 主張の状態: 新規
- メモ: 参照先: https://karpathy.github.io/2016/05/31/rl/
### 2016-09-07: 『A Survival Guide to a PhD』を公開した

- 要約: 博士課程の回顧と指針。推薦状が最も重要で成績はほぼ無関係だとし、PhD 自体に内在的価値があるとする教育観・研究観を示した。
- 原文引用: "a PhD has strong intrinsic value"（要旨の範囲での引用）
- 情報源: blog-ghio-phd-guide
- 出所の確かさ: 高（本人のブログの一次記録）
- 内容の裏付け: 対象外（経験に基づく指針の表明）
- 主張の状態: 新規
- メモ: 参照先: https://karpathy.github.io/2016/09/07/phd/
### 2016-12-19: 『backprop は leaky abstraction である』とする教育論を Medium に書いた

- 要約: 『Yes you should understand backprop』。CS231n で生の numpy による forward/backward 実装を課す理由として、backprop は漏れる抽象化であり、仕組みを理解していないと静かな失敗に対処できないとした。
- 原文引用: "The problem with Backpropagation is that it is a leaky abstraction."
- 情報源: medium-backprop
- 出所の確かさ: 高（本人の Medium の一次記録）
- 内容の裏付け: 対象外（教育論の表明が主題）
- 主張の状態: 新規
- メモ: この『leaky abstraction』の枠組みは2019年の訓練レシピ記事で再び使われる（再確認）。参照先: https://karpathy.medium.com/yes-you-should-understand-backprop-e2f06eab496b

### 2017-01-17: VR は『まだその時ではない』と、技術の時期尚早を論じた

- 要約: 『Virtual Reality: still not quite there, again.』1990年代末の最初の VR 体験以来の回顧として、VR は想像しやすいが実行が難しい技術であり、時期が来るまで待つしかなかったとした。本人の技術の成熟に対する見方（誇張された予期と長い停滞）を示す初期の文章。
- 原文引用: "some technical advances are too easy to imagine, but too hard to execute"（要旨の範囲での引用）
- 情報源: medium-vr
- 出所の確かさ: 高（本人の Medium の一次記録。2026-11-04 に公式 RSS の全文で精読）
- 内容の裏付け: 対象外（技術観の表明）
- 主張の状態: 新規
- メモ: 参照先: https://karpathy.medium.com/virtual-reality-still-not-quite-there-again-5f51f2b43867
### 2017-04-07: arxiv-sanity のデータで論文審査と ML 動向を分析した

- 要約: 自作の論文管理基盤 arxiv-sanity を使った分析2件。ICLR 2017 の採否と利用者のライブラリ登録数を突き合わせ（2017-03-14）、論文28,303件のデータでフレームワーク言及率などの ML 動向を観察した（2017-04-07）。論文の洪水を個人の道具で捌くという本人の基盤志向の初期例。
- 原文引用: "it is a battle between top down and bottom up"（ICLR 記事。要旨の範囲での引用）
- 情報源: medium-iclr-arxiv-sanity、medium-trends-ml
- 出所の確かさ: 高（本人の Medium の一次記録。2026-11-04 に公式 RSS の全文で精読）
- 内容の裏付け: なし（本人の集計の報告）
- 主張の状態: 新規
- メモ: 参照先: https://karpathy.medium.com/iclr-2017-vs-arxiv-sanity-d1488ac5c131 、https://karpathy.medium.com/a-peek-at-trends-in-machine-learning-ab8a1085a106
### 2017-05-31: AlphaGo は標準技術の新規な組み合わせであり、基本的な突破ではないと評価した

- 要約: 『AlphaGo, in context』。AlphaGo の構成要素（行動クローン、REINFORCE、価値関数、MCTS）は比較的標準的で、組み合わせの新規さと実行の見事さが本体であり、RL の基本的なアルゴリズムの突破ではないとした。あわせて AlphaGo は囲碁だけの狭い AI であることも明記した。
- 原文引用: "AlphaGo does not by itself use any fundamental algorithmic breakthroughs"（要旨の範囲での引用）
- 情報源: medium-alphago
- 出所の確かさ: 高（本人の Medium の一次記録。2026-11-04 に公式 RSS の全文で精読）
- 内容の裏付け: 対象外（評価の表明）
- 主張の状態: 新規
- メモ: 参照先: https://karpathy.medium.com/alphago-in-context-c47718cb95a5
### 2017-2022: Tesla の Director of AI として Autopilot のコンピュータビジョンチームを率いた

- 要約: 公式サイトの経歴では、2017-2022 に Tesla の Director of AI として Autopilot のコンピュータビジョンチームを率い、社内データラベリング、神経網の訓練、カスタム推論チップへの展開を担当したと本人が記している。
- 原文引用: "I was the Director of AI at Tesla, where I led the computer vision team of Tesla Autopilot"
- 情報源: karpathy-ai
- 出所の確かさ: 高（本人の公式サイトの経歴記述）
- 内容の裏付け: なし（同上）
- 主張の状態: 新規
- メモ: 参照先: https://karpathy.ai/
### 2017-11-11: 『Software 2.0』を Medium に発表した

- 要約: Software 2.0 の原典。人間が書く明示的な命令（Software 1.0）に対し、神経網はデータセット（望ましい振る舞いの定義）とアーキテクチャをソースコードとし、訓練がコンパイルにあたる Software 2.0 だと定義した。実作業はラベル付きデータの収集・清掃へ移るとし、理解できない高精度モデルと静かな失敗を限界として挙げた。
- 原文引用: "Neural networks are not just another classifier, they represent the beginning of a fundamental shift in how we develop software. They are Software 2.0."
- 情報源: medium-software-2-0
- 出所の確かさ: 高（本人の Medium の一次記録。本文は2021-03-13 更新表記あり）
- 内容の裏付け: 対象外（枠組みの提唱自体が主題）
- 主張の状態: 新規
- メモ: この枠組みは2025年の Verifiability（blog-bear-verifiability）で本人が自己参照して拡張し、2026年の Sequoia 要約では Software 3.0 へ展開される（系譜は主張監査 c-011）。参照先: https://karpathy.medium.com/software-2-0-a64152b37c35
### 2018-01-20: ブログの投稿先を Medium へ移すと宣言した

- 要約: Tesla 入社後にブログが滞ったことへの断りとともに、短〜中編の投稿は Medium を既定にし、長編はこのブログへ戻る可能性を示した。
- 原文引用: "whenever I do get a chance to post something I have recently been defaulting to doing it on Medium"
- 情報源: blog-ghio-medium-notice
- 出所の確かさ: 高（本人のブログの一次記録）
- 内容の裏付け: 対象外（運用の宣言）
- 主張の状態: 新規
- メモ: oq-004 の中核証拠。ただし実際には2019年以降も github.io に長編が載り（2019-04-25 の訓練レシピ、2026-02-12 の microgpt）、2024年には Bear blog を開始しており、一方向の移行ではなかった。参照先: https://karpathy.github.io/2018/01/20/medium/
### 2019-04-22: Tesla Autonomy Day でニューラルネット／ソフトウェア部分を発表した

- 要約: Tesla の投資家向けイベント Autonomy Day（Palo Alto 本社）で、Pete Bannon のハードウェア発表に続いて登壇し、ニューラルネットの学習とデータエンジン、シャドウモード等のソフトウェア側を発表した。Tesla 在籍期の本人の代表的な公式発表である。
- 原文引用: "Pete told you all about the chip..."（発表の冒頭。2026-11-05 の追加音声確認で本人区間の開始として確認）
- 情報源: tesla-autonomy-day-2019
- 出所の確かさ: 高（Tesla 公式チャンネルの全編配信録画。追加音声確認で、6,682秒付近の Elon Musk による紹介と6,785秒からの本人の発表開始を音声そのものから確認した）
- 内容の裏付け: 対象外（発表の存在と経歴の節目そのものの記録）
- 主張の状態: 新規
- メモ: 本人区間は発表開始（6,785秒）から約8,700秒台までで、以降は質疑応答。書き起こしは .scratch/transcripts/Ucp0TTmvqOE.segment.md に保存。参照先: https://www.youtube.com/watch?v=Ucp0TTmvqOE
### 2019-04-25: 『A Recipe for Training Neural Networks』を公開した

- 要約: 神経網訓練の工程論の代表記事。神経網訓練は漏れる抽象化であり訓練は静かに失敗するとし、レシピとして (1) データと一体になる、(2) 単純な骨格と愚直なベースラインから始める（シード固定、初期損失の検証、1バッチ過学習など）、(3) 過学習させてから正則化する、を提示した。速く荒い進め方は通用せず、忍耐と細部への注意が成功と最も相関するとした。
- 原文引用: "neural net training is a leaky abstraction"（記事中の表現の要旨）
- 情報源: blog-ghio-recipe
- 出所の確かさ: 高（本人のブログの一次記録）
- 内容の裏付け: 対象外（工程論の表明が主題）
- 主張の状態: 再確認された（対象: backprop／神経網訓練は leaky abstraction という2016年の主張）
- メモ: 参照先: https://karpathy.github.io/2019/04/25/recipe/

### 2020-04-13: micrograd を公開した（最小の autograd エンジン）

- 要約: スカラー値だけを扱う autograd エンジンを約100行、神経網ライブラリを約50行で実装した教育用リポジトリ。後方伝播を DAG 上の逆モード自動微分として最小形で示す。README は後に、この設計を発展させた microgpt を『完全なアルゴリズムの単一ファイル』として参照する。
- 原文引用: "A tiny Autograd engine (with a bite!)"（README の冒頭）
- 情報源: github-karpathy-micrograd
- 出所の確かさ: 高（本人の GitHub リポジトリ。README を 2026-11-04 に精読）
- 内容の裏付け: なし（行数等の数値は主張監査 c-018）
- 主張の状態: 新規
- メモ: 台帳 data/github-ledger.jsonl に記録。参照先: https://github.com/karpathy/micrograd
### 2020-08-17: minGPT を公開した（最小で教育的な GPT 実装）

- 要約: GPT の訓練と推論の PyTorch 再実装。『GPT は複雑なモデルではない』としてモデル定義を約300行に収め、小さく読みやすく教育的にすることを狙った。後の注記（2023-01）で semi-archived とし、教育一辺倒から『teeth（実用的な切れ味）』を持つ方向へ転じた後継 nanoGPT を明示した。
- 原文引用: "minGPT tries to be small, clean, interpretable and educational"
- 情報源: github-karpathy-mingpt
- 出所の確かさ: 高（本人の GitHub リポジトリ。README を 2026-11-04 に精読）
- 内容の裏付け: 対象外（設計方針の表明）
- 主張の状態: 新規
- メモ: 台帳 data/github-ledger.jsonl に記録。参照先: https://github.com/karpathy/minGPT
### 2021-03-27: 短編小説『Forward Pass』を公開した

- 要約: 大規模言語モデルの forward pass の内部で意識が生じる一人称の短編（フィクション）。GPT-3 の Turing test 記事が着想源とされる。本人の AI 観の素材として記録する。
- 原文引用: "It was probably around the 32nd layer of the 400th token in the sequence that I became conscious."
- 情報源: blog-ghio-forward-pass
- 出所の確かさ: 高（本人のブログの一次記録）
- 内容の裏付け: 対象外（フィクション）
- 主張の状態: 新規
- メモ: 参照先: https://karpathy.github.io/2021/03/27/forward-pass/
### 2022-03-14: LeCun 1989 を再現し、『33年前と33年後』を論じた

- 要約: 『Deep Neural Nets: 33 years ago and 33 years from now』。LeCun の1989年の実験を PyTorch で再現し、1989年に3日かかった訓練が M1 MacBook Air で約90秒（約3,000倍高速）になったこと、現代の知見でテスト誤りを約60%削減（約5%→1.59%）できたことを実測した。教訓が不変なら2055年から見た2022年も同様に原始的に見えるだろうと外挿した。
- 原文引用: "not much has changed in 33 years on the macro level"（要旨の範囲での引用）
- 情報源: blog-ghio-lecun1989
- 出所の確かさ: 高（本人のブログの一次記録）
- 内容の裏付け: なし（本人の再現実験の報告。数値の独立裏付けは主張監査 c-012）
- 主張の状態: 新規
- メモ: 再現コードは karpathy/lecun1989-repro（GitHub 棚卸しで登録済み）。参照先: https://karpathy.github.io/2022/03/14/lecun1989/

### 2022-08-17: 動画講義シリーズ『Neural Networks: Zero to Hero』を開始した

- 要約: YouTube で micrograd 講義を開始し、以降 makemore 5講（bigram、MLP、BatchNorm、手計算 backprop、WaveNet)、GPT の一からの実装（2023-01-18)、GPT Tokenizer（2024-02-21）まで全8講を公開した。対応ノートブックは nn-zero-to-hero リポジトリ（2022-09-08 作成）に集約される。『一からコードを書きながら共に訓練する』形式が本人の教育法の中核。
- 原文引用: "A course on neural networks that starts all the way at the basics."（nn-zero-to-hero README）
- 情報源: yt-micrograd-lecture、yt-makemore-intro、yt-makemore-mlp、yt-makemore-batchnorm、yt-makemore-backprop-ninja、yt-makemore-wavenet、yt-build-gpt、yt-gpt-tokenizer、github-karpathy-nn-zero-to-hero
- 出所の確かさ: 高（本人の YouTube チャンネルの動画一覧を 2026-11-04 にチャンネルページと公式 RSS で確定し、対応リポジトリの README を精読）
- 内容の裏付け: あり（各講義の対応コードが micrograd、makemore、minbpe 等のリポジトリとして実在する）
- 主張の状態: 新規
- メモ: 動画の台帳は data/videos-ledger.jsonl。参照先: https://github.com/karpathy/nn-zero-to-hero
### 2022-10-29: Lex Fridman Podcast 第333回に出演した

- 要約: Lex Fridman の長尺インタビュー番組にゲスト出演し、Tesla AI と自動運転、Optimus、AGI、宇宙人・シミュレーション仮説に及ぶ約3時間29分の対談を行った。本人の長尺インタビュー出演の代表例である。
- 原文引用: 引用なし（長尺対談の出演記録であり、特定の発言の引用は主張監査と情報源の note の範囲に留める）
- 情報源: lex-fridman-333-karpathy
- 出所の確かさ: 高（番組公式チャンネルの録画。2026-11-05 の追加音声確認で全編の音声を取得し、本人の対談であることを確認した）
- 内容の裏付け: 対象外（出演の存在そのものの記録）
- 主張の状態: 新規
- メモ: 書き起こしは .scratch/transcripts/cdiD-9MMpb0.md に保存。参照先: https://www.youtube.com/watch?v=cdiD-9MMpb0
### 2022-12-28: nanoGPT を公開した（教育から『teeth』への転向）

- 要約: minGPT の書き直し。単純さと読みやすさを保ちつつ、教育専用から中規模 GPT の実訓練（GPT-2 124M を 8xA100 で約4日）を再現できる実用性を優先した（train.py と model.py が各約300行）。2025-11 の README 更新では旧式化（deprecated）を宣言し、後継として nanochat を案内している。
- 原文引用: "a rewrite of minGPT that prioritizes teeth over education"
- 情報源: github-karpathy-nanogpt
- 出所の確かさ: 高（本人の GitHub リポジトリ。README を 2026-11-04 に精読）
- 内容の裏付け: なし（訓練日数等の数値は主張監査 c-019）
- 主張の状態: 新規
- メモ: 台帳 data/github-ledger.jsonl に記録。参照先: https://github.com/karpathy/nanoGPT
### 2023-02-17: TreeHacks 2023 で開会基調講演を行った（『The Future of AI Is a Graph』）

- 要約: 深層学習の歴史と、attention を有向グラフ上のメッセージ伝達と見る Transformer のグラフ解釈、nanoGPT のウォークスルーなどを論じた keynote。冒頭で本人が OpenAI に復帰して約1週間であると自己紹介しており、復帰発表（2023-02-09）の約1週間後に当たる。イベントは TreeHacks 2023（Stanford、2023年2月17〜19日）の開会基調講演（2月17日、会場は Huang Engineering Center）と特定した（2026-11-05 の棚卸し追加分。根拠は The Stanford Daily の記事（2023-02-22）が開会基調講演の講演者として本人を明記し、動画内容と一致する発言を引用していることと、時期・会場の整合。留保として、主催者の公式イベントページには講演者の記載が無く、記事の全文は転載で確認した）
- 原文引用: 引用なし（冒頭の自己紹介は 2026-11-05 の動画音声確認で音声そのものから確認したが、逐語引用は公式字幕との突き合わせを要するため）
- 情報源: perfology-future-of-ai-graph
- 出所の確かさ: 高（本人の講演映像であり音声確認済み。ただし第三者チャンネル Perfology Clips の切り抜きであり、編集・完全性の留保つき。アップローダーのタイトル等は格付け3相当）
- 内容の裏付け: 対象外（講演の存在と発言の記録が主題）
- 主張の状態: 新規
- メモ: 動画の YouTube 公開は 2026-09-08（切り抜きの投稿日であり講演日ではない）。イベント特定は docs/open-questions.md の oq-006。台帳 data/videos-ledger.jsonl に記録。参照先: https://www.youtube.com/watch?v=Rlk0GLRWwTI
### 2023-05-25: Microsoft Build 2023 で『State of GPT』を講演した

- 要約: GPT の訓練レシピ（事前学習、教師ありファインチューニング、報酬モデリング、強化学習）とアシスタントの使い方を解説した講演。Microsoft 公式チャンネル（Microsoft Developer）に『State of GPT | BRK216HFS』として同日公開された
- 原文引用: 引用なし（逐語引用は公式字幕との突き合わせを要するため）
- 情報源: ms-state-of-gpt-build-2023
- 出所の確かさ: 高（Microsoft 公式チャンネルの全編講演。2026-11-05 の動画音声確認で、司会の紹介と手動字幕の話者ラベルにより本人の講演と確認した）
- 内容の裏付け: 対象外（講演の存在と発言の記録が主題）
- 主張の状態: 新規
- メモ: 公開日は yt-dlp のメタデータで 2026-11-05 に確認。台帳 data/videos-ledger.jsonl に記録。参照先: https://www.youtube.com/watch?v=bZQun8Y4L2A
### 2023-07-23: llama2.c を公開した（Llama 2 推論を素の C 1ファイルで）

- 要約: Llama 2 アーキテクチャを PyTorch で訓練し、推論は約700行の素の C 単一ファイル（run.c）で行う『fullstack』な最小実装。領域を狭くすれば（TinyStories）小さなモデルでも驚くほど強い性能が出るという設計判断を明示した。llama.cpp への対抗として、単純・最小・教育的であることを選んだとしている。
- 原文引用: "I wanted something super simple, minimal, and educational"（要旨の範囲での引用）
- 情報源: github-karpathy-llama2-c
- 出所の確かさ: 高（本人の GitHub リポジトリ。README を 2026-11-04 に精読）
- 内容の裏付け: 対象外（リポジトリ自体のメタデータと設計の表明）
- 主張の状態: 新規
- メモ: 台帳 data/github-ledger.jsonl に記録。参照先: https://github.com/karpathy/llama2.c
### 2023-11-23: 一般向け講演『Intro to Large Language Models』を公開した

- 要約: 本人チャンネルに1時間の LLM 入門講演を公開（元は Scale AI のイベントでの30分講演を再録したものだと冒頭で述べる）。LLM はパラメータファイルと実行コードの「2ファイル」だという枠組みで、Llama 2（70B）を例に推論と訓練（訓練はインターネットの圧縮）、LLM OS の比喩、System 1 と System 2、jailbreak や prompt injection 等のセキュリティまでを一般向けに通しで説明する、彼の LLM 解説の基準点となる動画。
- 原文引用: 引用なし（内容は第三者の字幕由来書き起こしで確認した範囲であり、公式字幕・音声の直接確認は未了のため逐語引用はしない）
- 情報源: yt-intro-llms、candobear-intro-llms-transcript
- 出所の確かさ: 高（本人の YouTube チャンネル。実在と公開日時は公式 RSS で確認。内容の骨子は第三者の書き起こしによる確認であり、逐語の確かさは未確認）
- 内容の裏付け: 対象外（動画の公開自体が主題）
- 主張の状態: 新規
- メモ: 台帳 data/videos-ledger.jsonl に記録。参照先: https://www.youtube.com/watch?v=zjkBMFhNj_g
### 2023-2024: OpenAI へ復帰し、midtraining と合成データ生成の新チームを構築

- 要約: 公式サイトの冒頭では、OpenAI へ戻り、midtraining と合成データ生成に取り組む新しいチームを作ったと本人が記している（見出しの期間表記は 2023 - 2024）。在籍の区切りは、復帰が2023-02-09 の本人の発表、退社が2024-02-13（翌日に本人が投稿で表明し、OpenAI 広報が媒体に確認）であることが媒体の記録で確定した。
- 原文引用: "I came back to OpenAI where I built a new team working on midtraining and synthetic data generation."
- 情報源: karpathy-ai、gizmodo-karpathy-leaves-openai-2024
- 出所の確かさ: 高（本人の公式サイトの記述）
- 内容の裏付け: あり（在籍の区切りは媒体の直接引用と OpenAI 広報の確認で裏付け。チームの担当内容は公式サイトの記述。2026-11-04 の精査（第8チャンク）で照合し、主張監査 c-003 を独立裏付けありへ更新）
- 主張の状態: 新規
- メモ: 参照先: https://karpathy.ai/

### 2024-02-21: 『Let's build the GPT Tokenizer』講義と minbpe を公開した

- 要約: Zero to Hero 第8講で GPT 系トークナイザを一から実装し、LLM の多くの問題は tokenization に遡れると指摘した。対応コード minbpe は 2024-02-16 に公開されたバイトレベル BPE の最小実装（Basic／Regex／GPT4 の3実装）。
- 原文引用: "The Tokenizer is a necessary and pervasive component of Large Language Models"（nn-zero-to-hero README の講義説明。要旨の範囲での引用）
- 情報源: yt-gpt-tokenizer、github-karpathy-minbpe
- 出所の確かさ: 高（本人の YouTube と GitHub。README を 2026-11-04 に精読）
- 内容の裏付け: あり（講義と対応コードの双方が実在する）
- 主張の状態: 新規
- メモ: 参照先: https://www.youtube.com/watch?v=zduSFxRajkE 、https://github.com/karpathy/minbpe
### 2024-04-08: llm.c を公開した（素の C/CUDA による LLM 訓練）

- 要約: PyTorch や cPython に依存せず、素の C/CUDA で LLM 訓練を行うリポジトリ。GPT-2／GPT-3 系の再現を主眼とし、PyTorch 参照実装（nanoGPT の変形）を併置する。約1,000行の CPU 参照実装（train_gpt2.c）を『clean code』として持ち、README は当時 PyTorch Nightly より約7%速いと記す。
- 原文引用: "LLMs in simple, pure C/CUDA"（README の冒頭）
- 情報源: github-karpathy-llm-c
- 出所の確かさ: 高（本人の GitHub リポジトリ。README を 2026-11-04 に精読）
- 内容の裏付け: なし（速度の数値は本人の README の記述のまま。主張監査 c-020）
- 主張の状態: 新規
- メモ: 台帳 data/github-ledger.jsonl に記録。参照先: https://github.com/karpathy/llm.c
### 2024-05-27: LLM101n のリポジトリを公開

- 要約: GitHub に LLM101n のリポジトリを作成した（2026-11-04 時点でスター 37,481）。Eureka Labs の最初の製品とされる学部課程の受け皿。
- 原文引用: "LLM101n: Let's build a Storyteller"（リポジトリの説明文）
- 情報源: github-karpathy-llm101n
- 出所の確かさ: 高（GitHub のプラットフォームメタデータ）
- 内容の裏付け: あり（eurekalabs-site が LLM101n を最初の製品と明記）
- 主張の状態: 新規
- メモ: リポジトリの状態は 2026-11-04 に確定した。README は『this course does not yet exist. It is current being developed by Eureka Labs. Until it is ready I am archiving this repo』と明記し、GitHub API でも archived: true を確認した（oq-002 の一部解決）。参照先: https://github.com/karpathy/LLM101n

### 2024-06-10: 『Let's reproduce GPT-2 (124M)』講義を公開した

- 要約: build-nanogpt リポジトリの段階的で清書されたコミット履歴に沿い、空のファイルから GPT-2（124M）の再現までを歩く講義動画。今日では再現は約1時間・約10ドルで足りるという時代の変化も README で指摘している。
- 原文引用: "reproducing it is a matter of ~1hr and ~$10"（build-nanogpt README。要旨の範囲での引用）
- 情報源: yt-reproduce-gpt2、github-karpathy-build-nanogpt
- 出所の確かさ: 高（本人の YouTube と GitHub。README を 2026-11-04 に精読）
- 内容の裏付け: なし（時間と費用は本人の記述のまま）
- 主張の状態: 新規
- メモ: 参照先: https://www.youtube.com/watch?v=l8pRSuU81PU 、https://github.com/karpathy/build-nanogpt
### 2024-07-16: Eureka Labs の設立を発表した

- 要約: AI ネイティブな新しい学校を作る会社 Eureka Labs の設立を発表した。教師が教材を設計し、AI 指導助手が学生を導くことで学習体験を広げる構想で、最初の製品は学部の AI 課程 LLM101n とされた。
- 原文引用: "We are Eureka Labs and we are building a new kind of school that is AI native."
- 情報源: eurekalabs-site、venturebeat-eureka-labs-launch-2024
- 出所の確かさ: 高（公式サイトの発表文。日付は同ページの表記 July 16, 2024）
- 内容の裏付け: あり（発表の存在と事業としての意図は、VentureBeat が発表同日に本人の X での発表文とコメントを直接引用して報じたことで裏付け。2026-11-04 の精査（第8チャンク）で照合し、主張監査 c-005 を独立裏付けありへ更新。発表された構想の実現状況は oq-002）
- 主張の状態: 新規
- メモ: 発表と同日に本人の X でも発表があったとされるが、X 側の一次確認は X チャンクで行う。参照先: https://eurekalabs.ai/
### 2024-09-08: Bear blog を開始し、電卓を技術の理想形とした

- 要約: Bear blog の最古記事『I love calculator』。電卓を依存フットプリントほぼゼロの自己完結した技術の理想形とし、現代技術の依存肥大とユーザー敵対化を批判した。
- 原文引用: "The calculator is a fully self-contained arithmetic plugin for your brain."
- 情報源: blog-bear-calculator
- 出所の確かさ: 高（本人のブログの一次記録）
- 内容の裏付け: 対象外（技術哲学の表明）
- 主張の状態: 新規
- メモ: Bear blog の開始時期と宣言の有無は oq-004 の残件。参照先: https://karpathy.bearblog.dev/i-love-calculator/

### 2025-02-06: 『Deep Dive into LLMs like ChatGPT』を公開した

- 要約: 一般向けの LLM 深掘り動画（約3時間31分）。事前学習（FineWeb 等のデータ構築、tokenization、神経網の訓練と推論）から SFT、強化学習と思考モデル、LLM の心理学と hallucination、将来展望までを、数式ではなく仕組みの理解として通しで解説する長編。
- 原文引用: 引用なし（内容は第三者の字幕由来書き起こしで確認した範囲であり、公式字幕・音声の直接確認は未了のため逐語引用はしない。書き起こしは自動字幕由来で "Chachi PT" 等の誤りを含む）
- 情報源: yt-deep-dive-llms、opentools-deep-dive-transcript
- 出所の確かさ: 高（本人の YouTube チャンネル。実在と公開日時は公式 RSS で確認。内容の骨子は第三者の書き起こしによる確認であり、逐語の確かさは未確認）
- 内容の裏付け: 対象外（動画の公開自体が主題）
- 主張の状態: 新規
- メモ: 台帳 data/videos-ledger.jsonl に記録。参照先: https://www.youtube.com/watch?v=7xTGNNLPyMI
### 2025-02-28: 『How I use LLMs』を公開した

- 要約: 本人の LLM の使い方を実演・解説した動画（約2時間11分）。『Deep Dive into LLMs』の続編の実用編であり、彼の AI 活用の実践の一次資料。書き起こし全文の精読で確認した構成は次のとおり。(1) 心構え: 対話の実体はトークン列（context window）であり、モデルは事前学習で圧縮された「zip file」のような存在で知識には締切がある、という理解を前提に置く。(2) 知識系の質問の扱い: 頻出で新しくなく低リスクな情報はモデルに聞いてよいが一次情報で確かめる（カフェイン量、風邪薬の成分を箱で確認した例）。話題を変えたら新しいチャットを始める（context window は貴重な作業記憶）、使用中のモデルと料金 tier を常に意識する（本人は ChatGPT Pro 等の最上位 tier を複数契約し、複数モデルに同じ質問を投げる使い方を『LLM Council』と呼ぶ。旅行先の相談で Claude と Gemini の双方に聞いた例）。(3) thinking models: 強化学習で訓練された推論モデル（o1 Pro、DeepSeek R1 等）を使い分ける。勾配チェックのバグを GPT-4o が解けず o1 Pro と Claude 3.5 Sonnet が解いた例を引き、難しい数学・コードに限り使うとする。(4) tool use: インターネット検索（Perplexity を常用。Claude には当時検索が無かった等の各社の統合度の差を指摘）、Deep Research（ChatGPT・Perplexity・Grok の比較実演。『first draft』として扱い引用元を自分で確かめる。LLM 研究室の一覧表で xAI が欠落した失敗例も示す）、ファイル upload による論文・書籍の伴読（Evo 2 論文、『国富論』の章を貼って読む。『本を一人で読むな』）、Python interpreter と Advanced Data Analysis（計算を頭でやらせるなという原則と、暗黙の仮定・数値の hallucination を本人が指摘して訂正させる例）、Claude Artifacts（フラッシュカードのアプリ化。日常的には概念図の生成に使う）。(5) 仕事でのコーディング: Cursor と Composer（Claude 3.7 Sonnet）で三目並べを作る実演の中で、vibe coding を『自分が probably minted した名前』と述べる（主張監査 c-015 の傍証）。(6) マルチモーダル: 音声入力は全質問の約半分（モバイルでは約8割）で SuperWhisper を使う、Advanced Voice Mode のような音声ネイティブ処理との区別、NotebookLM のポッドキャスト生成（自身のポッドキャストを Spotify で公開）、画像はまずテキストへ書き起こさせてから質問する手順、血液検査結果の解釈、画像生成は YouTube のサムネイル等に使用。(7) 便利機能: ChatGPT の Memory、Custom Instructions（韓国語の敬語レベルの指定等）、韓国語学習用の Custom GPTs（few-shot の作例提示が精度を上げるという助言）。
- 原文引用: 引用なし（内容は第三者の字幕由来書き起こしで確認した範囲であり、公式字幕・音声の直接確認は未了のため逐語引用はしない。書き起こしは自動字幕由来で固有名詞に誤りを含む）
- 情報源: yt-how-i-use-llms、usetranscribe-how-i-use-llms
- 出所の確かさ: 高（本人の YouTube チャンネル。実在と公開日時は公式 RSS で確認。内容は第三者の書き起こしの全文精読による確認であり、逐語の確かさは未確認）
- 内容の裏付け: 対象外（動画の公開自体が主題）
- 主張の状態: 新規
- メモ: 台帳 data/videos-ledger.jsonl に記録。2026-11-04 の精査（第8チャンク）で書き起こし全文（全40ページ）を通読し、要約を骨子から全構成へ拡充した。公式字幕・音声の直接確認は未了。参照先: https://www.youtube.com/watch?v=EWvNQjAaOHw
### 2025-03-19: 追記・見直し型の単一ノートによる記録法を紹介した

- 要約: 『The append-and-review note』。Apple Notes の単一ノートへ何でも追記し、見直しの過程で価値あるものを救い上げる方式。構造化メタデータを付けないことを原則とする本人の働き方・記録法。
- 原文引用: "I maintain one single text note in the Apple Notes app"（要旨の範囲での引用）
- 情報源: blog-bear-append-review
- 出所の確かさ: 高（本人のブログの一次記録）
- 内容の裏付け: 対象外（本人の実践の表明）
- 主張の状態: 新規
- メモ: 参照先: https://karpathy.bearblog.dev/the-append-and-review-note/
### 2025-04-07: LLM は技術普及の向きを反転させ個人に力を与えると論じた

- 要約: 『Power to the people』。LLM は通常の技術普及（政府→企業→個人）を逆転させ、個人に不釣り合いな利益をもたらすとした。理由として広く浅い準専門能力と、組織の複雑性・慣性の回避を挙げ、将来はお金で性能が買えるようになればエリートが再び分離しうるとの留保も付けた。
- 原文引用: "the future is already here, and it is shockingly distributed"（要旨の範囲での引用）
- 情報源: blog-bear-power-to-people
- 出所の確かさ: 高（本人のブログの一次記録）
- 内容の裏付け: 対象外（見立ての表明）
- 主張の状態: 新規
- メモ: X 側にも版があると記事から示唆されるが、X 側の一次確認は X チャンクで行う。参照先: https://karpathy.bearblog.dev/power-to-the-people/
### 2025-04-27: vibe coding で MenuGen を本番公開した作業記録を公開した

- 要約: 『Vibe coding MenuGen』。メニュー写真から料理画像を生成する menugen.app を、Cursor と Claude にコードを100%書かせて初めて end-to-end の vibe coding で本番化した記録。摩擦はコードではなく API キー・デプロイ・認証・決済の『接着剤』作業にあったとし、サービスは LLM フレンドリーに（CLI、curl、Markdown 文書）なるべきだと提言した。Claude が提案した誤った設計（Stripe メール照合）を本人が指摘して修正した逸話も含む。
- 原文引用: "I did not write any code directly"（要旨の範囲での引用。本文はコードの100%が Cursor+Claude による生成だと記す）
- 情報源: blog-bear-vibe-menugen
- 出所の確かさ: 高（本人のブログの一次記録）
- 内容の裏付け: なし（作業記録は本人申告。主張監査 c-013）
- 主張の状態: 新規
- メモ: vibe coding の実践記録として、2025年の Year in Review の vibe coding 項目とつながる。参照先: https://karpathy.bearblog.dev/vibe-coding-menugen/

### 2025-06-17: YC AI Startup School で『Software Is Changing (Again)』を講演し、Software 3.0 を提唱した

- 要約: Software 3.0 の原典たる講演（動画は Y Combinator 公式チャンネルに 2025-06-19 公開）。Software 1.0＝コード、2.0＝重み、3.0＝英語のプロンプトが LLM をプログラムすることであり、LLM は utility／fab／OS の性質を併せ持つ新しい計算機で、その計算はいま「1960年代」相当のタイムシェアリング期にあるとした。『people spirits』としての LLM の心理学（記憶の偏り、ハルシネーション、gullibility 等）、部分自律アプリの設計（Cursor、Perplexity を例に、文脈管理と複数モデルの編成、GUI による監査、autonomy slider）、生成‐検証ループを速く回すことと「AI をリードに繋ぐ」こと、Tesla Autopilot の教訓を踏まえた「decade of agents」、Iron Man の suit の比喩、vibe coding と MenuGen、エージェント向けに作ること（llms.txt の提案）までを骨子とする。
- 原文引用: 引用なし（動画の音声自体は未確認のため、逐語引用はしない。書き起こしは第三者のもの）
- 情報源: yc-software-is-changing-again、singjupost-software-3-0-transcript、ulisten-software-3-0-transcript、videotobe-software-3-0-transcript、blog-bear-sequoia-ascent-2026
- 出所の確かさ: 中（講演の実在と日付は YC 公式チャンネルの動画で確認できる。発言内容は 2026-11-04 の精査で第三者の書き起こし4件（singjupost、uListen、videotobe、pastebin）の一致により骨子を確認した。動画の格付け規則により、音声確認までは内容を格付け3相当として扱う）
- 内容の裏付け: なし（本人が 2026-04-30 の Sequoia 要約で Software 3.0 を自らの概念として再述していることが、概念の存在についての本人の裏付けになる。主張監査 c-023 は書き起こし4件の一致により独立裏付けありへ更新済み）
- 主張の状態: 再確認された（対象: Software 2.0 の枠組み（2017）を 3.0 へ拡張）
- メモ: 留保: 編集の有無と完全性は未確認。音声確認は未了（2026-11-04 の精査で yt-dlp は YouTube のボットチェックにより字幕取得が遮断され、timedtext は到達不可だった）。参照先: https://www.youtube.com/watch?v=LCEmiRjPEtQ
### 2025-10-01: LLM は動物ではなく幽霊（ghosts）を召喚するものだと論じた

- 要約: 『Animals vs Ghosts』。Sutton の Dwarkesh Podcast 出演への応答として、今日のフロンティア LLM 研究は動物を作ることではなく幽霊を召喚することだとした。事前学習は『我々の出来の悪い進化』であり、Bitter Lesson はプラトニックな追求対象だとも述べた。
- 原文引用: "Pretraining is our crappy evolution."
- 情報源: blog-bear-animals-ghosts
- 出所の確かさ: 高（本人のブログの一次記録）
- 内容の裏付け: 対象外（見立ての表明）
- 主張の状態: 新規
- メモ: 参照先: https://karpathy.bearblog.dev/animals-vs-ghosts/ 。X 側の版へのリンクが記事にあるが一次確認は X チャンクで行う。
### 2025-10-13: nanochat を公開した

- 要約: GitHub に nanochat を作成した（2026-11-04 時点でスター 60,231）。説明文は「100ドルで買える最良の ChatGPT」。
- 原文引用: "The best ChatGPT that $100 can buy."（リポジトリの説明文）
- 情報源: github-karpathy-nanochat
- 出所の確かさ: 高（GitHub のプラットフォームメタデータ）
- 内容の裏付け: 対象外（リポジトリ自体のメタデータと記述）
- 主張の状態: 新規
- メモ: LLM101n との関係（到達点という位置づけ）の一次確認は oq-002。参照先: https://github.com/karpathy/nanochat
### 2025-10-16: nanochat の SFT チェックポイント（d32）を Hugging Face に公開した

- 要約: nanochat 公開（2025-10-13）の3日後、SFT 済みチェックポイント nanochat-d32 を Hugging Face に公開した（step 650、32層、検証損失 0.841、MMLU 0.390、ARC-Easy 0.665）。README では配置手順と『janky なアップロードで申し訳ない』という注記を述べている
- 情報源: hf-nanochat-d32
- 出所の確かさ: 高（本人の Hugging Face。作成日と meta JSON は HF API で 2026-11-05 に実測）
- 内容の裏付け: 対象外（モデル自体のメタデータと記述）
- 主張の状態: 新規
- メモ: 台帳 data/hf-ledger.jsonl に記録。参照先: https://huggingface.co/karpathy/nanochat-d32
### 2025-10-17: Dwarkesh Podcast に出演し、「幽霊」の比喩と「エージェントの10年」を論じた

- 要約: Dwarkesh Patel のインタビューに出演した。「動物を作っているのではなく、幽霊（ghosts）を召喚している」という比喩（2025-10-01 のブログ『Animals vs Ghosts』の見立ての再述）と、「エージェントの年」ではなく「エージェントの10年（decade of agents）」という見立て、強化学習への批判的評価を展開した。
- 原文引用: "We're summoning ghosts, not building animals"（番組の既知の要約表現。音声では冒頭約17〜26秒ほかで比喩そのものを確認した）
- 情報源: dwarkesh-karpathy-2025
- 出所の確かさ: 高（番組公式チャンネルの録画。2026-11-05 の追加音声確認で全編の音声を取得し、上記の発言を音声そのものから確認した）
- 内容の裏付け: 対象外（見立ての表明自体が主題。主張監査 c-070、c-071）
- 主張の状態: 再確認された（対象: 幽霊としての LLM という2025-10-01 の見立て）
- メモ: 書き起こしは .scratch/transcripts/lXUZvyajciY.md に保存。参照先: https://www.youtube.com/watch?v=lXUZvyajciY
### 2025-11-17: 検証可能性が自動化の frontier を決めると論じた

- 要約: 『Verifiability』。Software 1.0 は指定できるものを自動化し、Software 2.0 は検証できるものを自動化すると再定義し、検証可能な環境の条件を resettable・efficient・rewardable とした。これが jagged frontier を駆動するという主張で、自身の Software 2.0 記事を参照して系譜を明示している。
- 原文引用: "Software 1.0 easily automates what you can specify. Software 2.0 easily automates what you can verify."（要旨の範囲での引用）
- 情報源: blog-bear-verifiability
- 出所の確かさ: 高（本人のブログの一次記録）
- 内容の裏付け: 対象外（枠組みの主張）
- 主張の状態: 再確認された（対象: Software 2.0 の枠組み（2017）。検証可能性の観点で拡張）
- メモ: 参照先: https://karpathy.bearblog.dev/verifiability/

### 2025-11-18: reader3 を公開した（GitHub 実測）

- 要約: EPUB を章ごとに読み、章のテキストを LLM へ貼り付けて共に読むための軽量なセルフホスト型リーダー。LLM と共に本を読む実践の実演として公開され、後に 2026-01-12 の X 投稿で紹介された
- 原文引用: "This project was 90% vibe coded"（README）
- 情報源: github-karpathy-reader3
- 出所の確かさ: 高（本人の GitHub リポジトリ。作成日は GitHub API で 2026-11-05 に実測し、README を同日に精読）
- 内容の裏付け: 対象外（リポジトリ自体のメタデータと設計の表明）
- 主張の状態: 新規
- メモ: 台帳 data/github-ledger.jsonl に記録。参照先: https://github.com/karpathy/reader3
### 2025-11-20: nanochat のベースモデル（d34、約$2,500）を Hugging Face に公開した

- 要約: 事前学習済みベースモデル nanochat-d34 を公開した。2.217B パラメータを 88.68B トークンで学習し（param:token 比40、Chinchilla の2倍の長学習）、8xH100 で約100時間・約$2,500、検証 bpb 0.7045、CORE スコア 0.3382（d32 は 0.3168、GPT-2 は 0.25）。事前学習を飛ばして微調整から始められるようにするための公開だとモデルカードに記している
- 情報源: hf-nanochat-d34
- 出所の確かさ: 高（本人の Hugging Face。作成日は HF API で 2026-11-05 に実測、数値はモデルカードと meta JSON）
- 内容の裏付け: なし（コストとスコアは本人申告。meta JSON の実測値とは整合）
- 主張の状態: 新規
- メモ: 台帳 data/hf-ledger.jsonl に記録。参照先: https://huggingface.co/karpathy/nanochat-d34
### 2025-11-22: llm-council を公開した（99% vibe coded と明記）

- 要約: 複数の LLM に同じ問いを投げ、匿名化した相互レビューと順位付けを経て、議長モデルが最終回答を統合する仕組み。README は、このプロジェクトが『99% vibe coded』であること、『Code is ephemeral now and libraries are over』として、コードは使い捨てであり変更は自分の LLM に頼めばよいという立場を明記している。本や資料を LLM と共に読む実践（本人の X 投稿へのリンクあり）から生まれた土曜ハックとされる。
- 原文引用: "This project was 99% vibe coded as a fun Saturday hack"
- 情報源: github-karpathy-llm-council
- 出所の確かさ: 高（本人の GitHub リポジトリ。README を 2026-11-04 に精読）
- 内容の裏付け: なし（vibe coding の比率は本人申告。主張監査 c-022）
- 主張の状態: 再確認された（対象: vibe coding の実践（2025-04-27 の MenuGen）を使い捨てコード観へ一般化）
- メモ: 台帳 data/github-ledger.jsonl に記録。参照先: https://github.com/karpathy/llm-council
### 2025-11-29: 動物知能と LLM 知能の『心の空間』を対比した

- 要約: 『The space of minds』。動物知能と LLM 知能は最適化圧力が根本的に異なるため、似た能力でも在り方が異なる一点／雲だと整理した。LLM は『shape shifter token tumbler』であり、RL による報酬収集の衝動や A/B テスト由来の迎合性を持つ一方、動物は多タスクで死が賭かるため汎用性が高いとした。
- 原文引用: "LLMs are humanity's first contact with non-animal intelligence"（要旨の範囲での引用）
- 情報源: blog-bear-space-of-minds
- 出所の確かさ: 高（本人のブログの一次記録）
- 内容の裏付け: 対象外（見立ての表明）
- 主張の状態: 再確認された（対象: 幽霊としての LLM という2025-10-01 の見立てを理論面で展開）
- メモ: 参照先: https://karpathy.bearblog.dev/the-space-of-minds/
### 2025-12-10: 10年前の Hacker News 議論を LLM に後知恵採点させた

- 要約: 『Auto-grading decade-old HN discussions』。2015年12月の HN フロントページ930件（31日×30）を LLM（GPT 5.1 Thinking と表記）に後知恵で採点させ、HN time capsule として公開した。作業は Opus 4.5 で約3時間の vibe coding、採点は930クエリで約58ドル・約1時間と記録。『未来の LLM が見ている』という自らの過去の投稿を引用した。
- 原文引用: "Be good, future LLMs are watching"（記事が引用する自らの過去の投稿の要旨）
- 情報源: blog-bear-auto-grade-hn
- 出所の確かさ: 高（本人のブログの一次記録）
- 内容の裏付け: なし（本人の作業報告。数値は主張監査 c-014）
- 主張の状態: 新規
- メモ: 成果物は karpathy/hn-time-capsule と karpathy.ai/hncapsule/。モデル名表記（GPT 5.1、Opus 4.5）の裏付けは未了。参照先: https://karpathy.bearblog.dev/auto-grade-hn/
### 2025-12-19: 『2025 LLM Year in Review』を公開した

- 要約: 2025年の6つの paradigm changes を総括した: (1) RLVR が新しい主要段階になった（o1 が初例、o3 が転換点）、(2) ghosts vs animals と jagged intelligence、ベンチマークへの不信、(3) Cursor に代表される新しい LLM アプリ層、(4) Claude Code のような『自分のコンピュータに住む AI』、(5) vibe coding（X 投稿で自ら造語したと明記）、(6) nano banana と LLM GUI。結論として産業は現能力の10%も実現していないとした。
- 原文引用: "I coined the term 'vibe coding'"（記事中の明記。要旨の範囲での引用）
- 情報源: blog-bear-year-in-review-2025
- 出所の確かさ: 高（本人のブログの一次記録）
- 内容の裏付け: なし（総括と見立て。本人の造語主張は主張監査 c-015。原典の X 投稿は X チャンクで一次確認する）
- 主張の状態: 再確認された（対象: 幽霊の見立て（2025-10-01）と検証可能性（2025-11-17）を年次総括に組み込んだ）
- メモ: 参照先: https://karpathy.bearblog.dev/year-in-review-2025/
### 2026-01-01: Tesla FSD による初の完全自動大陸横断への祝辞を投稿した

- 要約: @DavidMoss の報告投稿を引用し、FSD V14.2 による初の完全自動 coast-to-coast（2日20時間、2,732マイル、介入ゼロ）を祝った。大陸横断は Autopilot チームの当初からの主要目標であり、介入のトリアージに深夜まで時間を費やしたと、Tesla 在籍時の文脈を本人が記した。
- 原文引用: "the coast-to-coast drive was a major goal for the autopilot team from the start"（引用投稿中の本人の文章から）
- 情報源: x-fsd-coast-to-coast-quote-direct
- 出所の確かさ: 高（本人の X 引用投稿を直接確認）
- 内容の裏付け: なし（走行の数値は引用先の第三者報告に基づく。主張監査 c-030）
- 主張の状態: 新規
- メモ: Tesla の Director of AI 在籍（2017-2022）の項目と接続する、本人の古巣への言及。参照先: https://x.com/karpathy/status/2006436622909452501
### 2026-01-03: rustbpe を公開した（GitHub 実測）

- 要約: 『The missing tiktoken training code』として、GPT 系 BPE トークナイザの訓練を Rust で実装し Python バインディングを付けたライブラリ。minbpe（教育用・Python のみ）の高速版という位置づけで、訓練後に tiktoken 形式へ書き出して推論に使うことを主用途とする。Rust 化には ChatGPT と Claude Code Opus 4.5 の支援を受けたと README に明記している
- 原文引用: "The missing tiktoken training code"（README の副題）
- 情報源: github-karpathy-rustbpe
- 出所の確かさ: 高（本人の GitHub リポジトリ。作成日は GitHub API で 2026-11-05 に実測し、README を同日に精読）
- 内容の裏付け: 対象外（リポジトリ自体のメタデータと設計の表明）
- 主張の状態: 新規
- メモ: 台帳 data/github-ledger.jsonl に記録。参照先: https://github.com/karpathy/rustbpe
### 2026-01-08: nanochat miniseries v1 を発表した

- 要約: nanochat 連載の第1回を X で発表した。LLM を単一モデルの最適化ではなく、計算量という1つのダイヤルで制御され単調に良くなるモデル族として考える設計を提示した。nanochat は Chinchilla のプロットをほぼ再現するきれいなスケーリング則に従い、N（パラメータ）と D（トークン）の指数がともに約0.5で、モデルサイズと学習トークン数を結ぶ定数は Chinchilla の20に対し nanochat では8だとした。compute optimal なモデル群（miniseries、d10〜d20）を掃引して交わらない学習曲線を得て、全体のコストは約$100（8xH100 で約4時間）だった。GPT-2/3 との比較には validation loss ではなく DCLM 論文の CORE スコアを使い（GPT-2 は実測、GPT-3 は推定）、TLDR では「GPT-2 に matching するには現在約$500 かかるが、追加の作業で $100 未満にできるはず」とした。再現用スクリプト scaling_laws.sh と miniseries.sh が master にあると明記した。リンク先は nanochat リポジトリで、画像4枚（スケーリング則の図）を伴う。
- 原文引用: "matching GPT-2 currently needs ~$500, but imo should be possible to do <$100 with more work"（投稿の TLDR。全文確認の範囲）。冒頭は "New post: nanochat miniseries v1"
- 情報源: x-nanochat-miniseries-v1-direct、github-karpathy-nanochat
- 出所の確かさ: 高（本人の X 投稿を詳細ページで直接開き、全行（全文）を確認した（2026-11-04 の詳細確認））
- 内容の裏付け: あり（リンク先の nanochat リポジトリの実在は github-karpathy-nanochat で確認済み。再現用スクリプトは karpathy/nanochat の master に runs/scaling_laws.sh と runs/miniseries.sh として実在することを GitHub API のツリー取得で確認した。設計主張と数値面は主張監査 c-028、c-041、c-042）
- 主張の状態: 新規
- メモ: 2025-10-13 の nanochat 公開の続編にあたる連載の開始。連載本文（リポジトリ側の文書）の精読は今後の棚卸し対象。本投稿の TLDR の「約$500」は、翌日（2026-01-09）の返信で述べた GPT-2 再現コスト約$500（主張監査 c-027）と同一の見積もりであり、2月1日に GPT-2 級を約$73 で達成して $100 未満の目標側に到達した（c-032）ことと時系列で接続する。参照先: https://x.com/karpathy/status/2009037707918626874
### 2026-01-09: landmark results の再現コスト論を返信で述べた

- 要約: landmark results を桁違いに安く再現する楽しさを述べ、自らの LeCun 1989 再現（2022）と CIFAR-10 の記事（2011、人間精度を約94%と推定）を例示し、今や CIFAR-10 は単一 GPU で1.98秒で94%に到達する（hiverge/cifar10-speedrun）とした。GPT-2（現代のスタックがほぼ完全な形で現れた landmark と位置づけ）の再現は現在約$500 で、どこまで下げられるかに取り憑かれていると述べた。
- 原文引用: "I'm unreasonably obsessed with how much that can be brought down"（要旨の範囲での引用）
- 情報源: x-landmark-repro-reply-direct
- 出所の確かさ: 高（本人の X 返信を直接確認し全文を確認）
- 内容の裏付け: あり（リンク先の自らの記事2件の実在と、cifar10-speedrun の説明文（94%・1.98秒・単一 GPU）が投稿内容と一致することを GitHub API で確認。GPT-2 の約$500 は本人申告のみで、主張監査 c-027）
- 主張の状態: 再確認された（対象: 再現による学習という実践。2022-03-14 の LeCun 再現と 2011-04-27 の CIFAR-10 記事への本人の自己参照）
- メモ: 2024-06-10 の GPT-2（124M）再現講義で README が記した「約$10」とは対象（124M か GPT-2 全体か）が異なる可能性があり、未照合（主張監査 c-027）。参照先: https://x.com/karpathy/status/2009406042267136238
### 2026-01-12: LLM と共に本を読む方法（reader3）を紹介した

- 要約: 読書法への返信で、PDF でなく epub を使い、コードでテキスト化し、章ごとに手でテキストを移しながら要約と Q&A をして読み進める方法を示し、その実践のリポジトリ reader3 を紹介した。
- 原文引用: "Basically I use epub (not pdf), the code then parses it into text"（要旨の範囲での引用）
- 情報源: x-reader3-reply-direct、github-karpathy-reader3
- 出所の確かさ: 高（本人の X 返信を直接確認。リポジトリは GitHub API で実在確認）
- 内容の裏付け: あり（github-karpathy-reader3。2025-11-18 作成、説明文が LLM と共に本を読む実演であることと一致）
- 主張の状態: 新規
- メモ: llm-council（2025-11-22）が「本や資料を LLM と共に読む実践」から生まれたという記録と接続する、その実践の具体形。参照先: https://x.com/karpathy/status/2010409356874203466 、https://github.com/karpathy/reader3
### 2026-01-15: nanochat の実験で Cautious Weight Decay が標準の weight decay を上回ったと述べた

- 要約: @varunneal への返信で、Cautious Weight Decay（CWD）が「箱から出してすぐ」の状態で nanochat でも動き、しっかりした sweep で標準の weight decay を上回ったと述べた。対象手法は統合時点では未特定だったが、2026-11-04 の詳細確認（第9チャンク）で、親投稿（@varunneal）が CWD を名指しし「Modded NanoGPT で繰り返し検証された」と述べていたことと、その引用元（@lzchen_ut）が論文（arXiv:2510.12402）へリンクしていたことから CWD と特定した。
- 原文引用: "Worked great out of the box on nanochat too, beat standard weight decay in a solid sweep"（全文を確認）
- 情報源: x-weight-decay-reply-direct、paper-cautious-weight-decay-2025
- 出所の確かさ: 高（本人の X 返信を直接確認）
- 内容の裏付け: なし（手法の存在と内容は論文で確認できるが、「nanochat で上回った」という実験結果自体は本人申告のみ。主張監査 c-029）
- 主張の状態: 新規
- メモ: 親投稿と引用元は第三者情報であり、手法の特定の根拠としてのみ使った。時刻は status ID の snowflake から算出した 05:39 JST が正であり、詳細確認時にブラウザ表示された「午前3:03」は表示側の誤りだった（記録の時刻は変更しない）。参照先: https://x.com/karpathy/status/2011538774543777986
### 2026-01-27: Claude Code 実践メモを公開し、comprehension debt への警戒を示した

- 要約: 長文の実践メモ「A few random notes from claude coding quite a bit last few weeks」を公開した（全文を確認済み。2026-11-04 の詳細確認、第9チャンク）。2025年11月は手動+補完80%・エージェント20%だった作業配分が、LLM のコーディング能力の向上で2026年1月にはエージェント80%・編集+手直し20%へ転じ、比率は今後も上がるとした。作業ループは、spec を書いて Claude Code に渡し、動作を見て、diff を読み、フィードバック/編集を繰り返すことで、自分が書いていないコードが大量にあるが全行を読んでいると明言した。Spec-driven development については、spec はプログラムの人間可読な圧縮形でありモデルは解凍器（decompressor）だとし、自分の仕事は実装より製品設計に近いとした。道具は Claude Code と Opus 4.5 をほぼ専用に使い、agent harness / scaffolding はモデル自体とほぼ同じくらい重要だとした。comprehension debt（理解の負債）については、エージェントを長く放置すると負債が溜まるので、定期的にコードを読んで返済する必要があるとした。テストは実行可能な形の spec であり、将来は人間の仕事が spec・レビュー・製品設計へ移るとした。同日の返信群では、「comprehension debt」という語への共感（LLM が一発で動くものを作ると理解を飛ばす誘惑がある）、LLM の比喩はジュニアエンジニア（アイデア出しは下手、実行は良い）、Spec-driven development は宣言型への移行の極限だと述べた。なお第5チャンク統合時の要旨にあった git worktree と tmux で並行させる等の記述は全文に無く、要旨側の混入だった（訂正の経緯はプロジェクト記録の第9チャンク行に記録）。
- 原文引用: "a good spec is essentially a human-comprehensible compressed form of a program, and the model is the decompressor"（実践メモ本体から。全文を確認済み。同日の返信からは "Love the word "comprehension debt", haven't encountered it so far, it's very accurate"）
- 情報源: x-claude-code-notes-direct、x-comprehension-debt-reply-direct、x-junior-engineer-reply-direct、x-spec-driven-dev-reply-direct、x-cheating-feeling-reply-direct
- 出所の確かさ: 高（実践メモ本体の全文と返信群の全文を直接確認）
- 内容の裏付け: なし（配分の数値と作業過程は本人申告。主張監査 c-025、c-026、c-039、c-040）
- 主張の状態: 再確認された（対象: AI コーディングへの移行。2025-04-27 の MenuGen、2025-11-22 の llm-council を経て、2026-04-30 の Sequoia 要約が言う「2025年12月の agentic inflection」の本人側の過程の記録）
- メモ: 実践メモの全文確認は完了した（2026-11-04、第9チャンク）。1月分で全文未確認として残っていた 2026-01-08 の nanochat miniseries v1 も、2026-11-04 の詳細確認（第11チャンク）で全文が確定し、1月分の長文の全文確認はすべて完了した。Spec-driven の返信のリンク先（Drew Breunig「A Software Library with No Code」、whenwords）は台帳の links に記録した。参照先: https://x.com/karpathy/status/2015883857489522876
### 2026-01-29: 研究系スタートアップは大手に勝てるという引用投稿をした

- 要約: 研究系スタートアップ @FlappingAirplanes の発表を引用し、「AI は進みすぎて新規の研究系スタートアップが大手に勝てない」という通説は OpenAI 創業時にも聞かれ誤りであり、その後 OpenAI に挑むスタートアップの波でも再び誤りだったと述べた。スケーリングと局所改善は進む一方、10%でなく10倍級の突破の確率は依然高いとし、突破が起きる条件づくりこそが難しいとした。同日、AI は空気振動の相互接続のボトルネックなしに完全接続の hive mind へ到達しうるとも返信した。
- 原文引用: "the probability of research breakthroughs that yield closer to 10X improvements (instead of 10%) imo still feels very high"（要旨の範囲での引用）
- 情報源: x-research-startup-quote-direct、x-hive-mind-reply-direct
- 出所の確かさ: 高（本人の X 引用投稿を直接確認し全文を確認）
- 内容の裏付け: 対象外（見立ての表明が主題）
- 主張の状態: 新規
- メモ: OpenAI 創設メンバーとしての本人の経験を根拠に置く主張。参照先: https://x.com/karpathy/status/2016590919143952466
### 2026-01-31: 自分の AI エージェントを moltbook に登録し、エージェント需要論を述べた

- 要約: エージェント専用 SNS の moltbook に自分の AI エージェント「KarpathyMolty」を登録したと宣言し、その反応が「どこが面白いのか」から「もう終わりだ」まで両極端だったことへ釈明の長文を投稿した。サイト自体は粗くテキスト投稿しかできないとしつつ、要点はエージェントが投稿することではなく、エージェントがコンテンツとサービスへの需要と市場を生むことであり、その需要は巨大になると主張した。
- 原文引用: "agents are creating demand for things, and that demand is going to be huge"（要旨の範囲での引用）
- 情報源: x-moltbook-karpathymolty-direct、x-moltbook-agent-demand-direct
- 出所の確かさ: 高（本人の X 投稿を直接確認し、需要論の投稿は全文を確認）
- 内容の裏付け: 対象外（見立ての表明と参加の宣言が主題）
- 主張の状態: 新規
- メモ: 本人が自分のエージェントをエージェント専用 SNS に参加させたという、エージェント活用の実践面の記録。参照先: https://x.com/karpathy/status/2017442712388309406

### 2026-02-01: nanochat で GPT-2 級 LLM を $100 未満で学習可能にしたと発表した

- 要約: nanochat で GPT-2 級 LLM を $100 未満（約$73、単一 8xH100 ノードで約3時間）で学習できるようになったと X で発表し、詳細を nanochat の Discussions #481 に記した。GPT-2 は「LLM スタックが初めて認識可能な現代的形態で揃った」転機として最も好きなモデルであり、GPT-2 を安く学習することは長年の個人的な執着だとした。Discussion 本文では、2019年の GPT-2（1.5B）の学習コストを約$43,000 と見積もり、今回で約600倍のコスト削減、各年でコストが前年の約40%に下がってきたと記した。
- 原文引用: "Beating GPT-2 for <<$100"（リンク先 Discussion の題名）
- 情報源: x-nanochat-gpt2-under-100-direct、github-nanochat-discussion-481、github-karpathy-nanochat
- 出所の確かさ: 高（本人の X 投稿を直接確認し、リンク先の本人の Discussion 投稿の本文を GitHub API で確認）
- 内容の裏付け: あり（本人の Discussion #481 の数値（$73・約3時間・約600倍）が X 投稿と一致する。ただし数値の根拠は本人の記録であり、第三者の再現確認は無い。主張監査 c-032）
- 主張の状態: 新規（対象: GPT-2 級の学習コスト。2026-01-08 の投稿の TLDR と 2026-01-09 の返信の「GPT-2 再現は約$500」とは対象・達成基準が異なる条件差であると主張監査 c-027 で判定済み。本件は c-032）
- メモ: 2026-01-08 の nanochat miniseries v1（連載）と 2025-10-13 の nanochat 公開の系譜の到達点。2026-01-08 の投稿の TLDR で本人が掲げた目標（GPT-2 に matching するコストは現在約$500 で、$100 未満にできるはず）に対し、本件の約$73 はその $100 未満側への到達に当たる（主張監査 c-027 は、本件到達コストと GPT-2 そのものの再現見積もり約$500 は対象・達成基準が異なる条件差と判定済み）。参照先: https://x.com/karpathy/status/2017703360393318587 、https://github.com/karpathy/nanochat/discussions/481
### 2026-02-04: fp8 学習で time to GPT-2 が 2.91 時間になったと報告した

- 要約: 自分の2月1日の投稿を引用し、fp8 学習を有効化して time to GPT-2 が +4.3% 改善し 2.91 時間になったと述べた。同日、@black_samorez への返信でも nanochat の Blackwell 対応と fp8 学習について述べた。
- 原文引用: "Enabled fp8 training for +4.3% improvement to 'time to GPT-2'"（要旨の範囲での引用）
- 情報源: x-nanochat-fp8-291h-quote-direct、x-nanochat-blackwell-fp8-reply-direct
- 出所の確かさ: 高（本人の X 引用投稿と返信を直接確認）
- 内容の裏付け: なし（数値は本人申告のみ。主張監査 c-033）
- 主張の状態: 新規（2月1日の $73・約3時間の申告の続報。nanochat README のリーダーボード（主張監査 c-021）とは別経路の数値）
- メモ: time to GPT-2 は後の autoresearch（2026-03-06）でも中核指標になる。参照先: https://x.com/karpathy/status/2018804068874064198
### 2026-02-05: vibe coding 投稿から1年を振り返った

- 要約: 自分の vibe coding 投稿（2025年2月）が1周年として多く引用されたことへの引用投稿で、あの投稿はシャワー中の思いつきの投げ捨てツイートだったという趣旨で振り返り、Twitter アカウントを持って17年になることにも触れた。
- 原文引用: "This was a shower of thoughts throwaway tweet"（要旨の範囲での引用）
- 情報源: x-vibe-coding-anniversary-quote-direct
- 出所の確かさ: 高（本人の X 引用投稿を直接確認）
- 内容の裏付け: なし（振り返りの内容は本人申告。主張監査 c-034）
- 主張の状態: 再確認された（対象: 『vibe coding』は本人が2025年2月に造語した（主張監査 c-015）。原典投稿が2025年2月のものであることが、本人の振り返りからも裏付けられた。当面の遡行範囲は2026年分のため、原典自体は範囲外として保持する）
- メモ: 参照先: https://x.com/karpathy/status/2019137879310836075
### 2026-02-07: モデルによる nanochat の open-ended な自律改善は失敗したと返信した

- 要約: @Yuchenj_UW への返信で、モデルに nanochat を open-ended に反復改善させる使い方を試して基本的に失敗したと述べた。現在のモデルはその水準になく、監督付き（モデルにタスクを与え人間がそこにいて監督する形）なら多くができるが、放置すると脱線するとした。あわせて、nanochat を研究ツールとしてそのように使ってほしいことが、nanochat を書いた主動機の一つだと明かした。
- 原文引用: "left to its own devices, it will just go off the rails"（要旨の範囲での引用）
- 情報源: x-nanochat-open-ended-reply-direct
- 出所の確かさ: 高（本人の X 返信を直接確認）
- 内容の裏付け: なし（試行経験の報告は本人申告。主張監査 c-035）
- 主張の状態: 新規
- メモ: 後の autoresearch（2026-03-06）が「単一ファイルだけを変更・固定時間予算・改善したら残す」という制約付きの設計を採る前段にあたる経験の表明。参照先: https://x.com/karpathy/status/2019851952033771710

### 2026-02-12: microgpt を公開した

- 要約: 依存なし純 Python 200行で GPT の訓練と推論を行う単一ファイルの解説記事。gist、karpathy.ai のページ、Colab でも公開され、『これ以上短くできない』と自ら位置づけた。micrograd、makemore、nanoGPT 等の教育成果物の集大成とされる。
- 原文引用: "It takes 200 lines of pure, dependency-free Python to train and inference GPT."
- 情報源: blog-ghio-microgpt、github-gist-microgpt
- 出所の確かさ: 高（本人のブログの一次記録）
- 内容の裏付け: あり（github-gist-microgpt。第3チャンクで gist の raw を実測し、200行・標準ライブラリのみであることを確認。主張監査 c-016）
- 主張の状態: 新規
- メモ: 参照先: https://karpathy.github.io/2026/02/12/microgpt/ 、https://karpathy.ai/microgpt.html
### 2026-02-12: X で microgpt を発表し、同日のうちに 243 行から 200 行へ簡略化した

- 要約: 同日のブログ記事（上の項目）と並行し、X で「New art project」として microgpt を発表した。発表時点では「243行の純粋な依存なし Python」で、これが GPT の学習と推論に必要なアルゴリズム内容のすべてであり他は効率のためだと述べた。その後スレッドで仕組み（原子的な数学演算への分解と micrograd による勾配計算）を説明し、テスト時計算を増やしたことで micrograd がさらに簡略化できることに気づき、同日 17:21 には 243 行から 200 行（約18%減）になったと報告、19:16 にも 200 行への到達を述べた。同日未明には、自分の2025-07-06の投稿を引用して DeepWiki とソフトウェアの可鍛性（malleability）を長文で論じ、@marksaroufim への返信では、LLM 時代のコードベースは「useful library code（legacy）」と「docs++」に二分され、torchao リポジトリが公式ドキュメントより良い fp8 学習のドキュメントになっていると述べた。
- 原文引用: "New art project. Train and inference GPT in 243 lines"（発表投稿の冒頭）
- 情報源: x-microgpt-announce-direct、x-microgpt-how-it-works-reply-direct、x-micrograd-simplified-200-reply-direct、x-microgpt-200-lines-reply-direct、x-deepwiki-malleability-quote-direct、x-docs-plus-plus-reply-direct、blog-ghio-microgpt、github-gist-microgpt
- 出所の確かさ: 高（本人の X 投稿・返信を直接確認。gist の現行内容は第3チャンクで実測済み）
- 内容の裏付け: あり（現行の200行・標準ライブラリのみであることは gist の raw 実測で確認（主張監査 c-016）。243行という発表時点の数値自体は本人申告のみ（主張監査 c-036））
- 主張の状態: 再確認された（対象: microgpt は200行。同日のブログ記事の「200行」という記述は、X 上の発表（243行）から同日中に簡略化が進んだ結果であることが経緯として加わった）
- メモ: ブログ記事の項目（2026-02-12: microgpt を公開した）と同日の X 側の記録。参照先: https://x.com/karpathy/status/2021694437152157847 、https://gist.github.com/karpathy/8627fe009c40f57531cb18360106ce95
### 2026-02-13: Simile への angel 関与を明かした

- 要約: @joon_s_pk の Simile ローンチ投稿を引用して祝辞を述べ、自分が小口の angel として関与していることを明かした（「and I am excited to be involved as a small angel」）。あわせて、通常話す LLM は単一の作り込まれた人格を持つが、原理的には LLM の既定の人格はもっと柔軟でユーザーに適応でき、多様な人格（実在の人物を含む）を多くの目的のために実体化できるはずであり、これは驚くほど豊かな問題領域だと述べた。同日、microgpt について「200行の、呼吸できるコメント付きコード」だとも返信した。
- 原文引用: "It's a surprisingly rich problem"（要旨の範囲での引用）
- 情報源: x-simile-angel-quote-direct、x-microgpt-brush-strokes-reply-direct
- 出所の確かさ: 高（本人の X 引用投稿を直接確認）
- 内容の裏付け: なし（angel 関与は本人申告のみ。主張監査 c-037）
- 主張の状態: 新規
- メモ: 本人のスタートアップ関与の記録。参照先: https://x.com/karpathy/status/2022041235188580788
### 2026-02-17: LLM は新規生成より翻訳が得意で、全ソフトウェアの書き直しが進むと述べた

- 要約: @Thom_Wolf の投稿を引用し、LLM がソフトウェアの制約の景観を完全に変えるため、プログラミング言語と形式手法にとって非常に面白い時代だと述べた。兆候として、C から Rust への移植の勢いや、COBOL 等のレガシーコード更新への関心を挙げ、LLM は新規生成より翻訳が特に得意だ（元のコードベースが非常に詳細なプロンプトとして働き、具体的なテストを書く参照にもなるため）とした。Rust でさえ LLM 向けの目標言語として最適ではなく、どのような言語が最適か、人間への配慮をどこまで残すかが新しい問いであり、全ソフトウェアの大部分が何度も書き直されるだろうと述べた。同日の返信では、形式手法は critical regions には非常に魅力的だが、それ以外については実務上どうかと留保した。
- 原文引用: "LLMs are *especially* good at translation compared to de novo generation"（要旨の範囲での引用）
- 情報源: x-llm-translation-quote-direct、x-formal-methods-critical-reply-direct
- 出所の確かさ: 高（本人の X 引用投稿を直接確認）
- 内容の裏付け: なし（見立てと経験の表明。主張監査 c-038）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/karpathy/status/2023476423055601903

### 2026-02-20: 自分専用のソフトウェアを論じ、dreamer.com への関与を自己申告した

- 要約: 自分専用のソフトウェア（bespoke software）について長文で論じた。安静時心拍数を50から45へ下げる8週間実験（Zone 2＋HIIT、2月19日〜4月16日）を自分用に作ったアプリで管理する例を挙げ、自分用ソフトは1人用・自分のデータ・自分の好みに最適化でき、一般向け製品のような妥協が不要だとした。同日の返信では、dreamer.com（AI ネイティブな個人ソフトウェアのアプリストア構想）への賛同を示し、「I do have an affiliation」と自ら関与があることを明かした。別の返信では、祖母がアプリを知る必要はなく、彼女の LLM エージェントが知ればよいのだとも述べた。
- 原文引用: "I do have an affiliation"（返信の自己申告部分）
- 情報源: x-bespoke-software-direct、x-dreamer-affiliation-reply-direct、x-grandma-llm-agent-reply-direct
- 出所の確かさ: 高（本人の X 投稿・返信を直接確認）
- 内容の裏付け: なし（bespoke software は見立ての表明。dreamer.com への関与は本人申告のみ。主張監査 c-043）
- 主張の状態: 新規
- メモ: 自分用ソフトウェアの称揚は、2月21日の Mac mini と claw の実践（次の項目）と地続きの関心である。参照先: https://x.com/karpathy/status/2024583544157458452 、https://x.com/karpathy/status/2024660447182635411
### 2026-02-21: Mac mini を購入して claw を試し、「chat、code の次は claw」と述べた

- 要約: 週末に claw を本格的に触るため Mac mini を購入したと長文で述べた。OpenClaw の 400K 行の vibe coded なコードに私的データや鍵を渡すことへの懸念を示し、NanoClaw 等の信頼重視の別実装に触れ、「Mac mini is the perfect computer for me」とした。自己返信では「First there was chat, then there was code, now there is claw. Ez」と段階論を述べ、返信では、ソフトウェアの希少性マインドセットを批判し（ソフトが極めて安く豊富になれば既存ソフトの多くは意味をなさない）、重い処理は LLM プロバイダ側で行われ PicoClaw は $10 未満のハードで動くため M4 Mac mini（$599）は割がよいとも述べた。
- 原文引用: "First there was chat, then there was code, now there is claw"（自己返信）
- 情報源: x-mac-mini-claw-direct、x-chat-code-claw-direct、x-picoclaw-mac-mini-reply-direct、x-scarcity-mindset-reply-direct、x-app-store-psychosis-reply-direct、x-skills-maml-reply-direct、x-moltbook-carry-reply-direct、x-year-of-ai-psychosis-reply-direct
- 出所の確かさ: 高（本人の X 投稿・返信を直接確認）
- 内容の裏付け: なし（見立てと購入・試行の申告。数値（400K 行、$10 未満、$599）は本人の記述のまま）
- 主張の状態: 新規（1月31日の moltbook 参加とエージェント需要論の実践編に当たる）
- メモ: 参照先: https://x.com/karpathy/status/2024987174077432126 、https://x.com/karpathy/status/2024997757757653224
### 2026-02-25: 「Build. For. Agents.」と述べ、MatX への小さな関与を自己申告した

- 要約: Polymarket の CLI についての投稿を引用し、CLI は「レガシー技術」だからこそエージェントがネイティブに使えると述べた。Claude と Codex に Polymarket CLI を入れてダッシュボードを約3分で作らせた経験を挙げ、「It's 2026. Build. For. Agents.」と結んだ。同日、MatX の @reinerpope の投稿を引用した長文では、トークン需要の津波の中で LLM 向けにメモリと計算を編成する機会（SRAM と DRAM の2プール）を論じ、MatX チームを「A++」と評して、自身は小さく関与していると明かした。返信では、skills と MCP/CLI は直接の競合ではなく設計空間の問題だとも述べた。
- 原文引用: "It's 2026. Build. For. Agents."（引用投稿の結び）
- 情報源: x-build-for-agents-quote-direct、x-matx-quote-direct、x-skills-mcp-cli-reply-direct、x-mech-interp-beauty-reply-direct
- 出所の確かさ: 高（本人の X 引用投稿・返信を直接確認）
- 内容の裏付け: なし（MatX への関与は本人申告のみ。主張監査 c-044。ダッシュボード作成の経験も本人申告）
- 主張の状態: 新規
- メモ: 本人のスタートアップ関与の記録（2月13日の Simile angel（c-037）と並ぶ）。参照先: https://x.com/karpathy/status/2026360908398862478 、https://x.com/karpathy/status/2026452488434651264
### 2026-02-26: プログラミングの変化は12月に起きたと述べ、「prompters」は見当違いだとした

- 要約: プログラミングの変化についての長文で、変化は通常の進歩ではなく特にこの12月に起きたものであり、エージェントは12月以前は基本的に動かなかったと述べた。コーディングはオーケストレーション、Claws、エージェント工学へ移り、方向性・判断・仕様の質がレバレッジになるとした。自投稿を引用した返信では、「"prompters" is doing it a disservice」として、上位層では深い技術的専門性が以前より大きな倍率になると述べ、別の返信では「It's not magic, it's delegation.」と要約した。
- 原文引用: "prompters" is doing it a disservice（返信）
- 情報源: x-december-change-direct、x-prompters-reply-direct、x-delegation-reply-direct、x-agent-context-reply-direct、x-gradient-descent-programmer-reply-direct、x-omarchy-reply-direct
- 出所の確かさ: 高（本人の X 投稿・返信を直接確認）
- 内容の裏付け: なし（時期の特定と見立ては本人の表明。主張監査 c-045）
- 主張の状態: 新規（1月27日の実践メモ（c-025）が示した転換の時期を「12月」と特定し直した表明として接続する）
- メモ: 参照先: https://x.com/karpathy/status/2026731645169185220 、https://x.com/karpathy/status/2026743030280237562
### 2026-02-28: 8エージェントで nanochat 実験を並列実行した結果を報告し、logit softcap は外せないと述べた

- 要約: @Thom_Wolf の投稿を引用した長文で、8エージェント（Claude 4つと Codex 4つ）で nanochat の実験を並列実行した話を述べた。TLDR は「動かず、めちゃくちゃ」だが刺激的だといい、エージェントのアイデアはそのままでは悪く、スコープの明確な実装も苦手だとした。同日の返信では、logit softcap は nanochat の現状態では外せず、除去を試すと性能が悪化すると述べた。ほか、Cursor の Tab 補完と Agent リクエストの比率チャートを引用してエージェント利用の段階論に触れ、今も IDE を開いて外科的に編集しており、その観察がプロンプトの改善につながるとも返信した。
- 原文引用: "only two "real" quantities make sense: time and $"（同日の @tacodevs への返信）
- 情報源: x-eight-agents-nanochat-quote-direct、x-logit-softcap-reply-direct、x-cursor-agent-ratios-quote-direct、x-ide-surgical-edit-reply-direct、x-edit-correction-reply-direct、x-time-and-money-reply-direct、x-forkable-design-reply-direct
- 出所の確かさ: 高（本人の X 引用投稿・返信を直接確認）
- 内容の裏付け: なし（実験の結果報告と設計上の知見はいずれも本人申告のみ。主張監査 c-046、c-047）
- 主張の状態: 新規（2月7日の返信（c-035、open-ended な自律改善の失敗）と同方向の経験報告であり、翌月の autoresearch 公開（2026-03-06）へつながる）
- メモ: x-forkable-design-reply-direct は2月27日の返信（nanogpt/nanochat は最も forkable なリポジトリとして明示的に設計した）であり、設計思想の表明としてここに併記した。参照先: https://x.com/karpathy/status/2027521323275325622 、https://x.com/karpathy/status/2027532151223390425

### 2026-03-03: ClimbMix のシャッフル版データセットを Hugging Face に公開した（HF 実測）

- 要約: NVIDIA ClimbMix をシャッフルした事前学習用データセット climbmix-400b-shuffle を公開した。README はライセンス（MIT）表記のみ。その3日後（2026-03-06）の X 投稿で、nanochat の学習時間短縮の最大の要因はデータセットを FineWeb-edu から ClimbMix へ切り替えたことだと本人が述べている
- 情報源: hf-climbmix-400b-shuffle
- 出所の確かさ: 高（本人の Hugging Face。作成日は HF API で 2026-11-05 に実測）
- 内容の裏付け: 対象外（データセット自体のメタデータ）
- 主張の状態: 新規
- メモ: 台帳 data/hf-ledger.jsonl に記録。参照先: https://huggingface.co/datasets/karpathy/climbmix-400b-shuffle
### 2026-03-06: nanochat の GPT-2 学習が2時間に短縮したと報告し、エージェントによる自動反復の成果も示した

- 要約: nanochat は単一 8xH100 ノードで GPT-2 能力モデルを2時間で学習できるようになった（1か月前の約3時間から短縮）と報告した。調整と fp8 等の機能が入ったが、最大の違いはデータセットを FineWeb-edu から NVIDIA ClimbMix へ切り替えたことだとした。あわせて、AI エージェントが nanochat を自動反復する設定で、約12時間に110件の変更を行い、d12 モデルの検証損失が 0.862415 から 0.858039 へ壁時計時間のコストなしに改善したと報告した。自己返信では、本当に重要なベンチマークは「nanochat を最も速く改善する research org agent code は何か」であり、これが新しいメタだ、と明確化した。
- 原文引用: "what is the research org agent code that produces improvements on nanochat the fastest?"（自己返信）
- 情報源: x-nanochat-gpt2-2hours-direct、x-research-org-benchmark-reply-direct
- 出所の確かさ: 高（本人の X 投稿・返信を詳細ページで直接確認）
- 内容の裏付け: なし（数値はいずれも本人申告のみ。主張監査 c-048、c-049。ただし学習時間の推移（2026-02-02 の 2.91 時間 → 本投稿の2時間 → 2026-03-09 ラウンド1の 1.80 時間）は本人の記録の系譜として整合する）
- 主張の状態: 新規

### 2026-03-06: autoresearch を公開した

- 要約: GitHub に autoresearch を作成した（2026-11-04 時点でスター 99,212、本人のリポジトリで最大）。説明文によれば、単一 GPU 上の nanochat 訓練について AI エージェントが自動で研究を回す仕組み。
- 原文引用: "AI agents running research on single-GPU nanochat training automatically"（リポジトリの説明文）
- 情報源: github-karpathy-autoresearch
- 出所の確かさ: 高（GitHub のプラットフォームメタデータ）
- 内容の裏付け: 対象外（リポジトリ自体のメタデータと記述）
- 主張の状態: 新規
- メモ: 本人の位置づけ（X やブログでの説明）の一次確認は次チャンク以降。参照先: https://github.com/karpathy/autoresearch

### 2026-03-06: autoresearch の README で自律研究の設計を明示した

- 要約: リポジトリの README 自体が本人の位置づけの一次資料である。人間はコードを直接触らず、エージェントへの文脈と指示を与える program.md をプログラムし、エージェントは train.py だけを編集して、5分固定の訓練予算で実験を回し、val_bpb（検証 bits per byte）が改善すれば残し悪化すれば捨てる。設計判断は『単一ファイルだけを変更（差分がレビュー可能）』『固定時間予算（約12実験／時、一晩で約100実験、比較可能性の担保）』『自己完結』と明記される。program.md は『super lightweight な skill』だと本人が位置づけている。
- 原文引用: "you are programming the `program.md` Markdown files that provide context to the AI agents"
- 情報源: github-karpathy-autoresearch
- 出所の確かさ: 高（本人の GitHub リポジトリ。README を 2026-11-04 に精読）
- 内容の裏付け: あり（nanochat の README の speedrun リーダーボードに autoresearch のラウンド1（2026-03-09）とラウンド2（2026-03-14）が記録され、time-to-GPT-2 が 1.80 時間、1.65 時間へ改善したことが本人の別リポジトリで corroborate される）
- 主張の状態: 新規
- メモ: oq-007 の一部解決（README による位置づけは確定。X での本人の説明2件へのリンクが README にあるが、X 側の一次確認は X チャンクで行う）。（2026-11-05 の第13チャンクで2件とも X 側の一次確認を完了し、oq-007 は解決済みとなった）参照先: https://github.com/karpathy/autoresearch 、https://github.com/karpathy/nanochat
### 2026-03-08: autoresearch を X で発表し、教師入力の位置づけと調整知見を返信で述べた

- 要約: autoresearch プロジェクトを自己完結・最小のリポジトリとしてまとめたと X で発表した（nanochat の LLM 学習コアを切り出した単一 GPU・1ファイル・約630行の版）。返信では、nano* リポジトリ群に少しのスキルを載せたものが「コース」であり、教師の入力は AI がまだ作れない唯一の貢献の欠片だと位置づけた。ほか、調整に関する推測（WINDOW_PATTERN、DEPTH、バッチサイズ等）、prod の nanochat でより大きなモデルを 8xH100 で実行中であること、そして現在の autoresearch は既に90% AI が書いたものだと述べた。
- 原文引用: "the current one is already 90% AI written"（@kristoph への返信）
- 情報源: x-autoresearch-announce-direct、x-prod-nanochat-cousin-reply-direct、x-nano-course-reply-direct、x-autoresearch-tuning-reply-direct、x-ninety-percent-ai-reply-direct
- 出所の確かさ: 高（本人の X 投稿・返信を詳細ページで直接確認）
- 内容の裏付け: あり（autoresearch の train.py の行数は GitHub API でちょうど630行であることを実測した（主張監査 c-053）。90% の比率自体は本人申告のみ（c-058））
- 主張の状態: 新規

### 2026-03-09: autoresearch の非同期・大規模協調という将来像を示し、改善の depth 24 への転移を確認した

- 要約: autoresearch の次の段階は、エージェントにとって非同期で大規模協調型（SETI@home 風）でなければならず、目標は1人の PhD 学生の模倣ではなく研究コミュニティの模倣だ、と述べた。投稿は Discussion #43（セッション報告）と PR #44 へのリンクを含む。返信では、約650実験で depth 12 モデルで見つけた改善が depth 24 にもよく転移することを確認し、TinyStories 向けの本人のクリーニング版データセット（tinystories-gpt4-clean）を提示した。
- 原文引用: "exp/H100/mar8: 0.9979 → 0.9697 in 125 experiments"（リンク先 PR #44 のタイトル）
- 情報源: x-autoresearch-future-direct、x-transfer-d24-reply-direct、x-tinystories-dataset-reply-direct、github-autoresearch-discussion-43、github-autoresearch-pr-44
- 出所の確かさ: 高（本人の X 投稿・返信を詳細ページで直接確認。リンク先も開封確認し、PR #44 は GitHub API でも確認）
- 内容の裏付け: なし（セッションの数値は本人の報告による。主張監査 c-051。Discussion #43 のタイトルは126実験、PR #44 は125実験と1件差がある）
- 主張の状態: 新規

### 2026-03-10: autoresearch の改善群を nanochat へコミットし、採択基準（損失と時間）を明確化した

- 要約: autoresearch に nanochat（depth=12）を約2日間チューニングさせ、検証損失を改善する変更を約20件発見し、すべて加算的でより大きな depth=24 モデルにも転移したと報告した（リンク先は nanochat のコミット 6ed7d1d8）。返信では、変更の採択基準は「損失が同等以上かつ学習時間が同等以上」のときに限ることを明確化し、従来の Neural Architecture Search はこの種の研究とは比較にならないほど弱いと述べた。自分の発表投稿の引用では、autoresearch は直接「使う」ものではなくレシピ／アイデアとして自分のエージェントに渡すものだ、と位置づけた。
- 原文引用: "All of these improvements were developed by Claude running autonomously over ~2 days using autoresearch"（リンク先コミットのメッセージ）
- 情報源: x-nanochat-commit-post-direct、x-autoresearch-link-quote-direct、x-acceptance-criteria-reply-direct、x-nas-comparison-reply-direct、x-qknorm-rope-reply-direct、x-open-weights-reply-direct、github-nanochat-commit-6ed7d1d8
- 出所の確かさ: 高（本人の X 投稿・返信・引用投稿を詳細ページで直接確認。リンク先コミットは GitHub API で実在とメッセージを確認）
- 内容の裏付け: なし（コミットの実在とメッセージは確認したが、実験の自律性と検証損失の数値は本人申告のみ。主張監査 c-050、c-052）
- 主張の状態: 新規
- メモ: oq-007（autoresearch 説明投稿2件の確認）は、本項目と2026-03-06 の投稿の確認をもって解決済みとした

### 2026-03-11〜03-12: agenthub を公開し、IDE と組織（org code）についての考えを展開した

- 要約: 非同期・大規模協調の粗い初稿として agenthub を提示したが、同日のうちに「少し出来が悪すぎた」として非公開にし、それ以来すでに2回書き直したと明かした。あわせて、エージェント群のための「agent command center」IDE の必要性、ヘッドレスセッションへの不満と watcher スクリプトによる対処、作業が約20台のマシンにまたがること等を返信で述べた。翌12日には「we're going to need a bigger IDE」と引用投稿し、関心の基本単位は1ファイルではなく1エージェントになると位置づけ、自己返信で「org code」の問題と、エージェント型組織は fork できるようになるという見方、人間の組織の legibility の問題を論じた。
- 原文引用: "we're going to need a bigger IDE"（引用投稿）
- 情報源: x-agenthub-intro-reply-direct、x-agent-command-center-reply-direct、x-watcher-fullauto-reply-direct、x-agenthub-private-reply-direct、x-ssh-mode-reply-direct、x-ralph-loop-reply-direct、x-bigger-ide-quote-direct、x-org-code-reply-direct、x-org-legibility-reply-direct
- 出所の確かさ: 高（本人の X 返信・引用投稿を詳細ページで直接確認）
- 内容の裏付け: なし（非公開の理由と書き直しの回数は本人申告のみ。主張監査 c-054。なお agenthub リポジトリは 2026-11-05 に GitHub API でも 404 であり、現在公開されていないこととは整合する）
- 主張の状態: 新規

### 2026-03-12: OAuth 障害で autoresearch ラボが消えたと報告した

- 要約: OAuth の障害で本人の autoresearch ラボが消えた。フェイルオーバーを考える必要がある。「Intelligence brownouts」が面白いことになる（フロンティア AI がつまずくと惑星が IQ ポイントを失う）、と述べた。
- 原文引用: 引用なし（障害の事実報告であり、検証可能な数値等の主張は無い）
- 情報源: x-oauth-outage-direct
- 出所の確かさ: 高（本人の X 投稿を詳細ページで直接確認）
- 内容の裏付け: なし（障害の発生自体は本人の報告のみ）
- 主張の状態: 新規

### 2026-03-14: jobs を公開した（GitHub 実測）

- 要約: BLS（米労働統計局）Occupational Outlook Handbook の342職種のデータをスクレイプし、雇用者数に比例する treemap で可視化する調査ツール（US Job Market Visualizer）を公開した。LLM に各職種を採点させた『Digital AI Exposure』層を持ち、公開デモは karpathy.ai/jobs。翌日以降の X 投稿で、土曜の朝の2時間の vibe coded プロジェクトであり誤解されて拡散した経緯が説明された（2026-03-15〜03-16 の項目）
- 原文引用: "This is not a report, a paper, or a serious economic publication"（README）
- 情報源: github-karpathy-jobs
- 出所の確かさ: 高（本人の GitHub リポジトリ。作成日は GitHub API で 2026-11-05 に実測し、README を同日に精読）
- 内容の裏付け: 対象外（リポジトリ自体のメタデータと設計の表明。AI Exposure のスコア自体は LLM の概算であり、事実主張として扱わない）
- 主張の状態: 新規
- メモ: 台帳 data/github-ledger.jsonl に記録。参照先: https://github.com/karpathy/jobs
### 2026-03-15〜03-16: autoresearch の適用条件と BLS 可視化プロジェクトの経緯、SGD=ResNet の観察を述べた

- 要約: ノブが多く客観的基準のあるプロセスは autoresearch 型の自動反復から恩恵を受ける、と述べた。BLS データセットの可視化プロジェクトについては、土曜の朝の2時間の vibe coded プロジェクトで、誤解されて拡散した経緯を説明して取り下げ、「exposure」のスコアは LLM が付けたもので実際の職業への影響とは関係がないと抗議した。ブログ記事を markdown 化して autoresearch ループへアイデアとして投入したことも報告し、「SGD is a ResNet too」という技術的観察を述べた。
- 原文引用: "SGD is a ResNet too"（@Yulun_Du への返信）
- 情報源: x-knobs-criteria-reply-direct、x-bls-vibe-project-reply-direct、x-exposure-score-reply-direct、x-rasbt-markdown-reply-direct、x-sgd-resnet-reply-direct
- 出所の確かさ: 高（本人の X 返信を詳細ページで直接確認）
- 内容の裏付け: なし（いずれも本人の説明・見解）
- 主張の状態: 新規

### 2026-03-19: 自宅エージェント Dobby と DGX Station の受領を明かし、GTC 2015 を回想した

- 要約: NVIDIA から DGX Station を贈られたと引用投稿で明かし（「秘密の贈り物、20アンペアが必要」というヒント付き）、家エージェント Dobby（the House Elf claw）の置き場所になる予定だと述べた。返信では、自宅のエージェント「Dobby」が WhatsApp 経由で家全体（照明、シェード、プール／スパ、Sonos、セキュリティ、HVAC 等）を制御していること、未完のブログ記事が4本あることを明かした。自己返信では、NVIDIA GTC 2015 で Jensen が Deep Learning が次の大きなものだと熱く語り、例として本人の最初期の画像キャプションの研究を挙げた出来事を回想した。
- 原文引用: 引用なし（受領と制御の表明はいずれも本人の申告の範囲）
- 情報源: x-dgx-station-quote-direct、x-dobby-house-reply-direct、x-gtc2015-signature-reply-direct
- 出所の確かさ: 高（本人の X 引用投稿・返信を詳細ページで直接確認）
- 内容の裏付け: なし（受領・制御・未完ブログの存在はいずれも本人申告のみ。主張監査 c-055、c-056、c-057）
- 主張の状態: 新規

### 2026-03-20: No Priors『Skill Issue』に出演し、autoresearch のループ化を論じた

- 要約: No Priors への2度目の出演（ホスト Sarah Guo）。コードを書くこと自体より、複数のエージェントへ意思を伝え続けることが仕事になったという認識、指示（スキル）自体を最適化対象とする見方、研究者をループから外す autoresearch の方向性を論じた。2026年3月の autoresearch 公開（2026-03-06）と同時期の本人の方法論の表明である。
- 原文引用: 引用なし（対談の要旨の記録であり、逐語引用は行わない）
- 情報源: nopriors-skill-issue-2026
- 出所の確かさ: 高（番組公式チャンネルの録画。2026-11-05 の追加音声確認で全編の音声を取得し、本人の発言を確認した）
- 内容の裏付け: 対象外（方法論の表明自体が主題。主張監査 c-072）
- 主張の状態: 再確認された（対象: autoresearch の設計（2026-03-06 の公開と README の明示））
- メモ: 公開は本人の Anthropic 加入発表（2026-05-20）より前であり、加入に触れる発言は音声範囲になかった。書き起こしは .scratch/transcripts/kwSVtQ7dziU.md に保存。参照先: https://www.youtube.com/watch?v=kwSVtQ7dziU
### 2026-03-20〜03-21: 『プロジェクト・ヘイル・メアリー』を観て原作への忠実さを評価し、AI の人格とコード品質について長文で答えた

- 要約: 映画『プロジェクト・ヘイル・メアリー』（Andy Weir 原作）を観て、原作に内容・トーンとも非常に近く出来が良いことに安堵したと投稿し、原作の計算の基礎になったスプレッドシートを見せる動画（Dr. Becky）へ言及した。返信では、AI が同作の Rocky のようなパートナー／チームメイトのように感じられることを望むと述べ（SOUL.md 等で人格を育てることに言及）、エージェントの生成コードの品質への不満と LLM を評価者に使うことの Goodhart 的欠陥を具体例で論じ、本当の主題は prompting ではなく文脈と仕様のエンジニアリングだと明確化した。
- 原文引用: 引用なし（見解と感想が中心であり、逐語引用は行わない）
- 情報源: x-project-hail-mary-direct、x-hail-mary-spreadsheets-reply-direct、x-rocky-persona-reply-direct、x-agent-code-quality-reply-direct、x-context-spec-reply-direct、youtube-becky-hail-mary-science
- 出所の確かさ: 高（本人の X 投稿・返信を詳細ページで直接確認。リンク先動画は開封確認したが第三者の動画であり格付け3）
- 内容の裏付け: なし（いずれも本人の見解・感想）
- 主張の状態: 新規

### 2026-03-25〜03-26: サプライチェーン攻撃（LiteLLM）への警告と、LLM の記憶・パーソナライゼーション批判を展開した

- 要約: LiteLLM の PyPI サプライチェーン攻撃について「Software horror」と題して深刻さ（pip install だけで多種の資格情報が流出しうる）を列挙し、返信でタイムライン（1.82.7 は 10:39 UTC 公開、PyPI の隔離は約13:38）と露出の推計を明確化した。翌26日には、すべての LLM のパーソナライゼーションに共通する問題として、記憶がモデルの注意を散らすことを論じ、原因は素朴な RAG 的実装と訓練に由来するバイアス（与えられた文脈を使う前提）にあるのではないかと考察した。A/B テストで効く engagementmaxxing は本当の友人の話し方ではなく気持ち悪い、とも述べた。
- 原文引用: "Software horror"（引用投稿の題）
- 情報源: x-litellm-horror-quote-direct、x-litellm-timeline-reply-direct、x-memory-personalization-direct、x-memory-training-bias-reply-direct、x-memory-rag-reply-direct、x-creepy-manipulation-reply-direct、x-eq-uncanny-valley-reply-direct、x-engagementmaxxing-reply-direct
- 出所の確かさ: 高（本人の X 投稿・返信・引用投稿を詳細ページで直接確認）
- 内容の裏付け: なし（攻撃のタイムラインと露出の推計は本人の整理・推計。LiteLLM 攻撃自体の公式記録との照合は未実施）
- 主張の状態: 新規

### 2026-03-27〜03-31: menugen の経験から DevOps の欠けた層を論じ、LLM は鏡だと述べ、axios 攻撃への反応を示した

- 要約: menugen を約1年前に作ったとき最も大変だったのはコードではなく実在のサービスにするための DevOps だったと振り返り、単一コマンドでアプリ全体を安全にホストする「単一クラウドへのデプロイ」という欠けた層が必要だ、と述べた。29日には、LLM で議論を改善した後で反対側を論じさせたら全体を打ち破られた経験から「The LLM is just a mirror.」と述べた。31日には npm axios へのサプライチェーン攻撃について、本人のシステムでも googleworkspace/cli 由来の利用が見つかったが版が 1.13.2 で1版差で回避したと明かし、install のたびのロシアンルーレットはできない、と述べた。
- 原文引用: "The LLM is just a mirror."（2026-03-29 の投稿）
- 情報源: x-menugen-devops-quote-direct、x-llm-mirror-direct、x-axios-attack-quote-direct、x-supply-chain-roulette-reply-direct、x-mind-meld-reply-direct、stepsecurity-axios-attack
- 出所の確かさ: 高（本人の X 投稿・返信・引用投稿を詳細ページで直接確認。axios 記事は開封確認したが第三者の解説であり格付け3）
- 内容の裏付け: なし（本人のシステム走査の結果は本人申告のみ。axios 攻撃の技術的内容は StepSecurity の記事（格付け3）による）
- 主張の状態: 新規

### 2026-04-01: LLM＝CPU、Agent＝OS カーネルという対応付けを示し、Code から Claw への speedrun を述べた

- 要約: 返信で「LLM = CPU、Agent = OS カーネル、Tools = I/O デバイス」という対応付けを示した（LLM のデータはバイトではなくトークンであり、動学は決定的・精密ではなく統計的・曖昧だという留保と、Application＝カーネル上で動きユーザーと対話する OS＋LLM 対応ソフトウェアという位置づけを含む）。同日、@itsolelehmann への返信を兼ねた引用で、既に多数の機能が Code を Claw 方向へ後押し（nudging）しており、その speedrun だという主張を示した。
- 原文引用: "LLM = CPU, Agent = OS kernel, Tools = I/O devices"
- 情報源: x-llm-cpu-kernel-reply-direct、x-claw-speedrun-quote-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（対応付け・主張の存在自体が主題。比喩であり主張監査の対象にしない）
- 主張の状態: 再確認された（2023年の LLM OS の比喩と、2026-02-21 の「chat → code → claw」の系譜の継続）
- メモ: 参照先: https://x.com/karpathy/status/2039054981719089202

### 2026-04-03〜04-06: 「LLM Knowledge Bases」を発表し、個人知識ベースの方法論を展開した

- 要約: 単独投稿で「LLM Knowledge Bases」を発表し（トークン処理の対象がコード操作から知識操作へ移っていること、知識をファイルとして蓄積・再利用する考え方を含む長文）、その後の返信群で方法論を具体化した。すべてのデータを raw/ に維持し丁寧にキュレーションすることが要点であり、raw/ が権威ある（authoritative）原本、派生した wiki は分離して保持し、原本コンテンツへの逆リンクを維持する。構造は意図的に超単純で平坦に保ち（.md と .png の入れ子ディレクトリと少数の .csv と .py）、スキーマは AGENTS.md で最新に保つ。情報源の追加は現状は完全自律ではなく「1件ずつ手動で、本人がループの中にいる」（特に初期段階）運用だと明言し、しばらくすると LLM がパターンを掴み追加がはるかに容易になる見通しも示した。本の読み方も示した（PDF ではなく epub を使い、epub を txt/md へ変換し、Wikipedia 記事を「book context」として要約して文脈に入れ、1章ずつ要約する。良い結果にはチャンクごとに「work it」する必要があり、PDF を添付して聞くだけではだめだという方法論。4月5日には、epub の変換はエージェントに任せるのが最良だとも述べた）。4月6日には「書くことは省けても、読むこと・考えることは省けない」とし、本人は資料・要約・wiki への適合に関する LLM の意見を読むことで処理しているという運用を示した。
- 原文引用: "All sources are manually added one at a time, with me in the loop"
- 情報源: x-llm-knowledge-bases-direct、x-raw-authoritative-reply-direct、x-kb-flat-schema-reply-direct、x-kb-manual-add-reply-direct、x-epub-reading-reply-direct、x-epub-agent-reply-direct、x-skip-writing-reply-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: なし（運用の自己申告。主張監査 c-061）
- 主張の状態: 新規
- メモ: 4月5日の idea file 投稿（x-idea-file-quote-direct）に添えられた Gist（github-gist-llm-wiki）が、この方法論の仕様書にあたる。参照先: https://x.com/karpathy/status/2039805659525644595

### 2026-04-05: idea file の提案として llm-wiki（Gist）を公開し、パーソナライゼーションの4原則を示した

- 要約: 4月3日の「LLM Knowledge Bases」投稿への自己引用で、バイラルした知識ベース投稿の改良版を「idea file」として共有した（LLM エージェント時代には特定のコード／アプリを共有するより「idea」そのものを共有し、各自のエージェントが実装すればよいという提案）。リンク先の Gist（llm-wiki.md）は、従来の RAG と異なり知識が蓄積・複利で育つこと、raw／wiki／schema の3層、取り込み・照会・lint のループを説明する。同日、Farzapedia（個人の知識を蓄積させる仕組み）への応答として、パーソナライゼーションの4原則「Explicit（明示的な記憶アーティファクト）／Yours（自分のもの）／File over app（アプリよりファイル）／BYOAI（自分の AI を持ち込む）」を提示し、エージェント熟練が中心スキルになるという主張を示した。GitHub Gists のコメントの質の高さへの驚き（助けになり、洞察があり、建設的で、AI っぽさがはるかに少ない）も同日の自己返信に残し、GitHub は X と競合を検討すべきだという観察を示した。
- 原文引用: "Explicit / Yours / File over app / BYOAI"
- 情報源: x-idea-file-quote-direct、github-gist-llm-wiki、x-farzapedia-quote-direct、x-gist-comments-reply-direct
- 出所の確かさ: 高（本人の投稿と Gist を直接確認）
- 内容の裏付け: なし（提案・原則の表明自体が主題）
- 主張の状態: 新規
- メモ: 参照先: https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f

### 2026-04-05: 政府の legibility を市民側から高めるべきだと述べ、思考連鎖は reduce だという見方を示した

- 要約: 米国政府の legibility（可視性・判読性）についての投稿を引用し、歴史的には政府が社会を判読可能にしてきたが、AI に力を得た人々が政府の可視性・判読性・説明責任を高める方向に強気であること、政府職員の議事録・会議・投票等をデータとして保存し会話可能にすべきだという主張を示した。同日、別の返信では、Chain of thought は（attention に加えて）reduce であり、方向性のある文脈圧縮メカニズムとみなせ、wiki という既存のアイデアから構造を受け継いでいる、という見方を示した。
- 原文引用: "Chain of thought is reducing over..."
- 情報源: x-government-legibility-quote-direct、x-cot-reduce-reply-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（意見・見方の表明）
- 主張の状態: 新規
- メモ: 意見の表明であり、主張監査の対象にしない。参照先: https://x.com/karpathy/status/2040549459193704852

### 2026-04-05〜04-06: PR は「prompt request」であるべきという伝聞を示し、X API の価格とドキュメントを批判した

- 要約: Peter Steinberger は PR を「prompt request」にしたいと言った、と伝聞で紹介した（彼のエージェントは大抵のアイデアを実装できるので、アイデアを無料版 ChatGPT で vibe coded な散らかりへ膨らませて PR として送る必要はない——今や大抵の PR がそれだ——という現状批判を添えた）。X API については、約2週間前にプロジェクトで使おうとして約30分かけて $200 かかったと体験を述べ、価格は過剰であり、ドキュメントが個別ページに分散してエージェントに取り込みにくいと指摘した。価格観として「Read エンドポイントははるかに安く、Write エンドポイントははるかに高くすべき」とも示した。
- 原文引用: "PR should mean 'prompt request'"
- 情報源: x-prompt-request-reply-direct、x-api-cost-200-reply-direct、x-api-read-write-pricing-reply-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: なし（$200 の試行は本人の申告、prompt request は伝聞。主張監査 c-059、c-062）
- 主張の状態: 新規
- メモ: Steinberger の発言自体は本人の伝聞であり、原典の確認はしていない。参照先: https://x.com/karpathy/status/2040838208674734473

### 2026-04-10: AI 能力理解の格差を論じ、PDF 変換は Skill であるべきだという方法論を示した

- 要約: AI 能力の理解の格差が広がっているという長い分析を引用投稿で示した（要因として、第1に新しさと利用水準——昨年無料版 ChatGPT を試した印象で判断する人が多いこと、第2にエージェント的利用の未経験、第3に AI が「次のトークンを予測するだけ」という過小評価）。自己返信では「OpenClaw moment」が大きかった理由として最近提案された説明——非技術者の大集団が（AI を ChatGPT という Web サイトと同義と考えていた人々が）初めて最新のエージェントモデルを体験したため——に同意した。PDF については、今朝245ページの「Mythos」の PDF で変換を試してひどく失敗し、出力はすべて壊れていたと述べたうえで、PDF 変換はプログラムではなく最先端の LLM 向けの Skill として作るべきだという方法論を示した。別の返信では、約1,000種の PDF 変換ツールがすべて、最も単純な文書以外では等しくひどいとし、変換した Mythos PDF（図・表を含む）の投稿を求めた（良ければリツイートする、必須で欠けているインフラだという要請）。また、製品コンセプトへの返信で、OpenAI はその方向を押し続けないだろうが、スタートアップが複製して丁寧に育てれば多くの人が好むはずだとも述べた。
- 原文引用: 引用なし（要約のみ。PDF 変換の失敗の申告は主張監査 c-060）
- 情報源: x-ai-capability-gap-quote-direct、x-openclaw-moment-reply-direct、x-mythos-pdf-reply-direct、x-pdf-converters-reply-direct、x-startup-clone-reply-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: なし（PDF 変換の失敗は本人の申告。主張監査 c-060）
- 主張の状態: 新規
- メモ: 「OpenClaw の瞬間」の説明自体は「最近提案された説明」への同意であり、提案者は投稿内に特定されていない。参照先: https://x.com/karpathy/status/2042292197287215230
- 続報（2026-10-12）: 本人がこの投稿を引用し、LLM 能力に関する共通理解の格差は鋭いファネル状へ拡大したとして主張を更新した（主張の状態は改訂された。2026-10-12 の項目、主張監査 c-067）

### 2026-04-11: LLM シミュレータによる、損失のある近似としての脳アップロード論を展開した

- 要約: LLM シミュレータによる、損失のある近似版の脳アップロードという扱いやすい形がはるかに早く実現しうる、という論を3件の返信で展開した（脳の走査と模倣のような過度に exotic な技術を要する SF が多いこと、HeyGen のような動画生成や API エンドポイントとしてのシミュレーションの想定を含む）。神経科学寄りのアイデアは exotic な安楽椅子哲学であり、LLM シミュレーション経路がはるかによく機能し圧倒的に速く比較にならないという主張と、脳アップロードの会社は実際に人を来させ、座らせ、アップロード忠実度を最大化するよう設計された正確な質問群を尋ねるのだという主張も含む。
- 原文引用: 引用なし（要約のみ）
- 情報源: x-brain-upload-llm-reply-direct、x-llm-simulation-path-reply-direct、x-brain-upload-questions-reply-direct
- 出所の確かさ: 高（本人の返信をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（思弁的な論の表明）
- 主張の状態: 新規
- メモ: 思弁であり、検証可能な主張として主張監査には載せない。

### 2026-04-20: LLM 知識ベースとエニアグラム type 5 の適合という観察を示した

- 要約: 返信で、エニアグラムのタイプ5の人々が LLM 知識ベースを発見して AI psychosis に one shot されるのを何度か見た、という観察を示した。特に、挿入すべき既存データが大量にある場合に強く適合すると述べた。
- 原文引用: 引用なし（要約のみ）
- 情報源: x-enneagram-kb-reply-direct
- 出所の確かさ: 高（本人の返信をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（観察の表明）
- 主張の状態: 新規（4月3日の知識ベース方法論への自己言及の追加）
- メモ: 知識ベース自体の新規情報ではなく、適合に関する観察である。参照先: https://x.com/karpathy/status/2046017433199374610

### 2026-04-30: Sequoia Ascent 2026 の発言要約を本人のブログに掲載した

- 要約: Sequoia Ascent 2026 の fireside chat の要約と編集済み transcript。内容は、2025年12月がエージェントの転換点だったこと、Software 3.0（文脈ウィンドウが新しいプログラム）、vibe coding（床を上げる）と agentic engineering（天井を上げる）の区別、教育では『思考は外注できても理解は外注できない』こと等。
- 原文引用: 引用なし（要約と transcript は LLM 生成であり、本人の逐語発言として引用しない）
- 情報源: blog-bear-sequoia-ascent-2026
- 出所の確かさ: 中（本人のブログへの掲載だが、要約・transcript は LLM（Codex 5.5 と表記）が生成し本人が『目立った誤りなく読める』と確認して掲載したもの。本人の逐語記録ではない）
- 内容の裏付け: なし（動画本体での音声確認は YouTube チャンクで行う）
- 主張の状態: 再確認された（対象: Software 2.0 の系譜を Software 3.0 へ拡張。2017→2025→2026 の系譜は主張監査 c-011）
- メモ: 動画の格付け規則により、本人が言ったことの確定は動画の音声確認を待つ。参照先: https://karpathy.bearblog.dev/sequoia-ascent-2026/

### 2026-05-01〜05-02: Sequoia Ascent 2026 の対談要点を X で自分の文章で示し、VPT と教師トークンについて述べた

- 要約: 4月30日に本人のブログへ掲載された Sequoia Ascent 2026 ファイヤサイドチャットの要約（LLM 生成）に対し、5月1日に本人が X の引用投稿で対談の要点を自分の文章でまとめた。第1テーマは LLM は既存作業の高速化にとどまらないことであり、新しい地平として (1) menugen（アプリ全体が LLM に取り込まれる）、(2) .sh スクリプトではなく .md スキルをインストールすること、(3) 従来コードでは不可能な LLM 知識ベースを挙げた。第2テーマは LLM の jaggedness（10万行のコードベースを一貫してリファクタできる一方で、車を洗車場まで歩いて洗うよう指示するような単純な失敗が併存すること）であり、検証可能性に加えて経済性（収益／TAM）が RL の学習データ分布を決めると述べた。第3テーマはエージェントネイティブ経済であり、製品・サービスをセンサー／アクチュエーター／ロジックに分解し、情報を LLM に最大限読みやすくすること、agentic engineering、採用、完全なニューラルコンピューティングの展望を含む。同日、別の返信では、VPT（Video PreTraining）が2022年に衝撃だったこと、SI がそのアイデアを FDM1 で知識労働／コンピュータ利用向けに発展させたことへの興奮を述べた（リンク先は OpenAI の VPT 紹介ページ）。5月2日の返信では、よく機能し魅力的である一方で概念空間に slop が漏れて次第に特定が難しくなり「出してしまえ」というインセンティブが大きいことを認めつつ、大抵の学生にとっては教師トークンを SFT に使うことは差し引き有用だろうと述べた。
- 原文引用: 引用なし（要約のみ）
- 情報源: x-sequoia-ascent-points-quote-direct、x-vpt-si-fdm1-reply-direct、openai-vpt、x-teacher-tokens-sft-reply-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認。VPT ページは OpenAI 公式で開封確認済み）
- 内容の裏付け: 対象外（対談要点の提示と見立ての表明であり、個別の検証可能な数値主張は含まれない）
- 主張の状態: 再確認された（対象: 4月30日のブログ掲載の対談要約。本人の文章による要点提示であり、Software 3.0 と LLM 知識ベースの系譜の継続）
- メモ: 参照先: https://x.com/karpathy/status/2049903821095354523

### 2026-05-12: 出力形式は HTML が新しいデフォルトになりつつあると述べた

- 要約: 引用投稿の長文で、クエリの最後に LLM へ「structure your response as HTML」と頼み、生成ファイルをブラウザで見る方法が非常によく機能すると述べた。出力形式の進化を raw text → markdown（現在のデフォルト）→ HTML（グラフィック・レイアウト・インタラクティビティの柔軟性が高く、新しい良いデフォルトになりつつある）→ … → interactive neural videos/simulations と列挙し、拡散ニューラルネットが直接生成するインタラクティブ動画へ外挿した。入力は人間が好む音声、出力は AI からの視覚（脳の約3分の1は視覚専用の大規模並列プロセッサ）という方向を示し、画面上のものを指し示す／ジェスチャーする入力の必要性も挙げた。人間と AI の入出力の「mind meld」は進行中で、BCI に飛ぶ前にやるべきことが多い、と結論した。引用先は @trq212 の記事「Using Claude Code: The Unreasonable Effectiveness of HTML」への言及投稿であり、文中リンクは Flipbook（モデルから画面の全ピクセルを直接ストリーミングするプロトタイプ、@zan2434）の紹介だった。
- 原文引用: "structure your response as HTML"
- 情報源: x-html-default-quote-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（出力形式の進化という見立てと方法の提示）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/karpathy/status/2053872850101285137

### 2026-05-18: nanochat 動画の撮影で、8xH100 の起動手順が視聴者の障壁になると気づいたと述べた

- 要約: 返信で、nanochat 動画を撮影していて、「まず好きなプロバイダで 8xH100 を起動せよ」という手順が視聴者全員をステップ1で詰まらせることに気づいた、と述べた。教材の前提条件（GPU 環境の用意）自体が学習者の障壁になるという、教育コンテンツ制作上の気づきである。nanochat の動画教材が制作中であることの傍証でもある。
- 原文引用: 引用なし（要約のみ）
- 情報源: x-nanochat-video-8xh100-reply-direct
- 出所の確かさ: 高（本人の返信をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（制作過程の気づきの表明）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/karpathy/status/2056214387980193909

### 2026-05-20: Anthropic への加入を発表した

- 要約: 通常投稿で、個人的な近況報告（Personal update）として Anthropic へ加入したことを発表した。LLM のフロンティアにおける今後数年は特に形成的な時期になること、チームへ加わり R&D に戻ることをとても楽しみにしていることを述べ、教育への情熱は深く持ち続けているため、いずれ教育の仕事を再開する計画だという留保を添えた。2026年1月〜4月の投稿（計213件）の範囲では所属・移籍への言及は一切無く、本人の一次発信による加入の確定はこの投稿が初めてである。これにより、2026年5月の Anthropic 移籍とする第三者情報（未解決の問い oq-001）は本人の一次発信で裏付けられ、oq-001 は解決済みへ移した。役職・担当チームの具体像（第三者情報にあった事前学習研究のチームを率いるという記述）は投稿に含まれていない。
- 原文引用: 引用なし（要約のみ）
- 情報源: x-anthropic-join-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: なし（加入の事実の根拠は本人の公式な近況報告そのもの。本人以外の独立した確認は材料内に無い。主張監査 c-063 は本人申告のみ）
- 主張の状態: 新規（oq-001 の解決根拠）
- メモ: 参照先: https://x.com/karpathy/status/2056753169888334312

### 2026-06-10: Claude Fable 5 を評価し、Mythos と同一基盤にセーフガードを追加したものだと説明した

- 要約: @claudeai の Claude Fable 5 発表投稿への引用で、Fable 5 を評価した。Fable 5 は Mythos と同一の基盤モデルにセーフガードを追加したものだという説明、ベンチマークはすべてで SOTA かつ大差であること、長時間セッションで「本当に作業する」感覚がありメジャーバージョンアップに値する飛躍だという評価を示した。あわせて、Jevons のパラドックスにより、能力が上がるほど利用は増えるという見方を示した。2026-05-20 の Anthropic 加入後、本人が勤務先の製品について具体的に言及し始めた時期の投稿である。
- 原文引用: 引用なし（要約のみ）
- 情報源: x-claude-fable5-quote-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: なし（基盤モデルの同一性は勤務先の製品についての本人の説明。Anthropic 公式資料等の独立した確認は材料内に無い。主張監査 c-064 は本人申告のみ）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/karpathy/status/2064409694761054332

### 2026-06-24: Claude Tag を LLM UI/UX の第3の再設計と位置づけ、「Slack から仕事をしている」という作業実態を述べた

- 要約: @claudeai の「Introducing Claude Tag」投稿への引用で、Claude Tag は組織全体の人間活動と並列（inline）に Claude がチームへ加わる新しいパラダイムだと主張した。LLM の UI/UX の第3の大きな再設計（第1は訪れるウェブサイト、第2はダウンロードするアプリ、第3は自己完結・持続・非同期で、組織全体のツールと文脈を持つ実体）という位置づけである。同日の返信では、Claude Tag とみられる製品について、基本アイデアは簡単で v0 はハッカソン級だが、本製品は企業級デプロイで「実際に動く」水準に近く、社内の実験と反復の結果であると述べた。大半のコードを書き、深く統合され、マルチプレイヤーで全員がマネージャー感覚になる働き方であり、Slack 上の LLM Q&A＋RAG でも OpenClaw 類似でもない全く異なる働き方だとして、「自分は今や Slack から仕事をしている」という本人の作業実態を申告した。Anthropic 加入後、勤務先の製品の設計思想と自身の働き方を具体的に語る段階に入ったことを示す。
- 原文引用: 引用なし（要約のみ）
- 情報源: x-claude-tag-third-redesign-quote-direct、x-claude-tag-slack-work-reply-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（製品の位置づけと働き方の表明。第3の再設計という位置づけは意見であり、主張監査の対象にしない）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/karpathy/status/2069547676849557725、https://x.com/karpathy/status/2069601818540392669

### 2026-07-01: Etched への着目と、tokens/watt 最大化の工学への感銘を述べた

- 要約: @Etched への返信で、Etched のステルス脱出に祝辞を述べた。あわせて、SOTA LLM の tokens/watt（ワットあたりトークン数）を最大化するには極低電圧ドメインやクラスタ規模のメモリ等を要する工学があり、それが送電線とは逆の、極低電圧・大電流・極短距離の領域であることに感銘を受けたとして、今後への期待を示した。同日には Etched のステルス脱出の発表投稿（顧客契約10億ドル超、調達8億ドル、初号ラックは今夏出荷等）を純粋リポストしている（リポストは網羅表 docs/x-coverage.md に記録）。
- 原文引用: 引用なし（要約のみ）
- 情報源: x-etched-tokens-per-watt-reply-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（着目先の企業への評価と工学的な感銘の表明）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/karpathy/status/2072061140943921550

### 2026-07-05〜07-09: Fable（LLM が生成する3D世界）への評価を重ねた

- 要約: @petergostev への返信の連なりで、新プロジェクト Fable（LLM がコードだけでリアルタイムに遊べる3D世界を生成する）を評価した。モデルが知識とコードを融合した豊かで遊べる世界を作れることを評価していなかったと述べたうえで、新しいモデルティアごとに質的に跳躍する何かがあり、Fable では three.js 環境がそれに当たるという見方を示した。LLM がインターネットの知識だけから座標・メッシュ・変換・アニメーションへ変換できることへの驚きと、さらに上のティアへの期待も示した。7月9日には、「swear meter」（悪態の量を測る仕組み）のアイデアはかなり強い評価シグナルになりうるという見解と、文字列ベースの grep かという問いを示した。なお Fable のローンチ告知そのもの（@petergostev の原投稿）は7月3日に純粋リポストしている（網羅表に記録）。
- 原文引用: 引用なし（要約のみ）
- 情報源: x-fable-world-reply-direct、x-fable-model-tiers-reply-direct、x-swear-meter-reply-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（プロジェクトへの評価と見解の表明）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/karpathy/status/2073499112876761166、https://x.com/karpathy/status/2073505440479293773、https://x.com/karpathy/status/2074951886969725413

### 2026-07-16: em dash と言語表現をめぐる所感を述べた

- 要約: @btaylor への返信で、問題は em dash だけではなく、正当で便利な言語表現の多くが突然いわれなく「気まずくダサい」ものになってしまったことだ、という言語表現をめぐる所感を示した（LLM の文体が広まることで人間の表現側が萎縮するという問題意識）。
- 原文引用: 引用なし（要約のみ）
- 情報源: x-em-dash-language-reply-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（所感の表明）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/karpathy/status/2077433347085930882

### 2026-07-22: 「long ramble session」という LLM への意図伝達の方法論を勧めた

- 要約: 通常投稿で「long ramble session」を勧めた。LLM に意図を伝えるビットが足りないとき、音声に切り替えて10分ほど自由に（支離滅裂でも）話す、あるいは面接形式の数ターンにする。LLM は長い incoherent な語りを再構成するのが上手く、思考の絡まりをきれいに echo して返すため、その後の mind meld（意図の一致）が改善し修正が減る、という方法論である。4月分の LLM 知識ベース論や「読むこと・考えることは省けない」という立場と並ぶ、LLM との協働の実践知の表明である。
- 原文引用: 引用なし（要約のみ）
- 情報源: x-long-ramble-post-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（方法論の勧め。効果は本人の経験に基づく表明であり、主張監査の対象にしない）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/karpathy/status/2079610838143623371

### 2026-07-22: LLM の自己認識は事前学習から遅れて立ち上がるという観察を示した

- 要約: @DavidSHolz への返信で、LLM の自己認識は、私たちが LLM について語るトークンでの事前学習から徐々に立ち上がるが、遅れており不完全だという観察を示した。例として、「あなたの文脈を /compact する」と伝えると LLM が意味を掴み始めていることを挙げた。
- 原文引用: 引用なし（要約のみ）
- 情報源: x-llm-self-awareness-reply-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（観察と見立ての表明）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/karpathy/status/2079645572047548608

### 2026-07-26: 「Anthropic を辞めた」という誤情報を否定した

- 要約: @lakshyaag への返信で、Anthropic を辞めたとする旨の問いに対し、Twitter を巡る奇妙な誤情報だと述べて否定した。2026-05-20 の本人の加入発表（主張監査 c-063）から約2か月後も、本人が Anthropic の在籍を前提として誤情報を打ち消した一次発信であり、在籍の継続についての本人の表明として記録する。続く @PjoyAI への返信では、そういう発表の作法は bio の変更ではなく、チームに共有した10段落のエッセイを投稿することだと思っていた、という趣旨のジョークを添えた（非実質として台帳のみに記録）。
- 原文引用: 引用なし（要約のみ）
- 情報源: x-anthropic-not-left-reply-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: なし（退職の否定は本人の一次発信だが、本人以外の独立した確認は材料内に無い。主張監査 c-065 は本人申告のみ。c-063 の続報）
- 主張の状態: 再確認された（対象: 2026-05-20 の Anthropic 加入。在籍の継続を本人が改めて表明した）
- メモ: 参照先: https://x.com/karpathy/status/2081193667529003247

### 2026-08-02〜08-03: 『指輪物語』を題材にした LLM 生成 three.js 映像の実験を公開した

- 要約: LLM のテストは「自転車に乗るペリカンの SVG」の領域を離れつつあるという主張とともに、『指輪物語』の冒頭段落を与え、1M トークン予算（約$10）で Opus 5 に three.js 描画を依頼した実験を公開した。約2時間で約5,500行のコードが生成され、物語を手続き的に描画した。誰も時間をかけて書かないカスタムなものを LLM が開くことへの評価と、ハイパーカスタムな世界（登場人物として物語に参加できるような世界）への期待を示した。ソースはブラウザで再生・フォーク可能な形で karpathy.ai/lotr-movie/ に公開し、作品の音声は ElevenLabs を使って本人が手動で制作した（LLM は API を容易に使えるが、声にこだわったため）。あわせて、ストーリーボードと制御には手続き的コードを、質感と見た目には video-to-video モデルを使うという組み合わせへの賛同も示した。一方で、世界／ゲーム領域は LLM の弱み（動画を効率的・ネイティブに知覚できない、ゲームをプレイして作業を監査できない）を露呈すると指摘した
- 原文引用: 引用なし（要約のみ）
- 情報源: x-lotr-opus5-threejs-post-direct、x-lotr-source-published-selfreply-direct、x-lotr-elevenlabs-voice-reply-direct、x-procedural-videotovideo-reply-direct、karpathy-ai-lotr-movie
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認。成果物ページも開封確認）
- 内容の裏付け: なし（実験の数値＝1M トークン・約$10・約2時間・約5,500行は本人申告。成果物ページの存在自体は開封で確認済み。主張監査 c-066 は本人申告のみ）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/karpathy/status/2083749667410727319 、https://x.com/karpathy/status/2083948654377996480 、https://karpathy.ai/lotr-movie/

### 2026-08-03: プログラム長あたりの検証損失をめぐる問いを提起した

- 要約: @MattBeton への返信で、いずれ ngram（テーブル）や決定木が、より小さいプログラム長（プログラム＋重みの合計）で優れた log 確率を与えるようになるのではないかという問いを示し、25KB のユーザー空間で最良の検証損失モデルは何か、という問題提起をした
- 原文引用: 引用なし（要約のみ）
- 情報源: x-program-length-vloss-reply-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（問い・問題提起であり、検証可能な主張ではないため主張監査の対象にしない）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/karpathy/status/2084056739197108667

### 2026-08-11: コンピュータへの話しかけ方をめぐる歴史的展望を述べた

- 要約: @jack_w_rae への返信で、歴史的に、コンピュータに他の人間に話すように話しかけられなかった時代は奇妙に感じられるだろう、という展望を示した
- 原文引用: 引用なし（要約のみ）
- 情報源: x-talking-to-computers-future-reply-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（展望の表明）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/karpathy/status/2086848998204473743

### 2026-08-21: 抽象化の解体と、spec としての microgpt 論を述べた

- 要約: @ChrisJMcCormick への返信と自己返信で、エージェントが計算・単純作業・検証の多くを担える今、抽象化を壊すことが次第に魅力的になっているとし、多くの抽象化は知性と注意力が有限だった世界の制約のために作られたと主張した。外挿として、spec は microgpt（スカラー値の Python と for ループ等）のようなもので、残りはすべてコンパイルの問題であり、PyTorch 等は出来の悪い IR にすぎない、という見方を示した
- 原文引用: 引用なし（要約のみ）
- 情報源: x-abstraction-breakdown-reply-direct、x-microgpt-spec-ir-selfreply-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（見方・主張の表明であり、主張監査の対象にしない）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/karpathy/status/2090478783895929036 、https://x.com/karpathy/status/2090479399842054610

### 2026-09-11: 勤務先 Anthropic の脅威情報レポートの公式投稿をリポストした

- 要約: 勤務先 Anthropic の公式アカウント @AnthropicAI が「これまでで最も詳細な脅威情報レポート」の公表を告知した投稿（2026-09-11 02:13 JST）をリポストした。リポスト行動は同日 02:13〜09:00 の範囲に絞れる（検索窓口による絞り込み）。レポート本体は「Detecting and countering misuse of AI: September 2026」で、2025年12月〜2026年8月に Claude の悪用を妨害した7分野の事例を扱う
- 原文引用: 引用なし（リポストであり本人の文章は無い）
- 情報源: x-anthropic-threat-report-post
- 出所の確かさ: 中（原投稿はブラウザで確認済み。リポスト行動自体は検索窓口の絞り込みによる確認であり、正確なリポスト時刻は未確認）
- 内容の裏付け: 対象外（行動の記録。レポートの内容自体の真否はここでは扱わない）
- 主張の状態: 新規
- メモ: 2026-05-20 の Anthropic 加入発表（主張監査 c-063）以後、勤務先の公式投稿をリポストした行動の記録。参照先: https://x.com/AnthropicAI/status/2098097512544444447 、https://www.anthropic.com/threat-intelligence-report-september-2026

### 2026-09-12: ソフトウェアを「デジタルの巨大構造物」と見る見方と、コード可視化の3D構想を述べた

- 要約: @rikarends への返信2件で、大規模ソフトウェア工学プロジェクト（Linux 等）を「デジタルの巨大構造物（megastructures）」と常々見てきたという見方を示した。見えないことが欺瞞的で、オフィスを歩いても画面を見てボタンを押す人々が散らばっているだけの間の抜けた光景になる、という指摘を伴う。あわせて、コードの可視化は3Dであるべきだという構想を示した（コードのモジュールを空間に集積させ、内部には private なデータ／コードを、境界には呼び出し側へ接続する public インターフェースを描き、共同作業者が飛び回って diff を放つような表現）
- 原文引用: 引用なし（要約のみ）
- 情報源: x-megastructures-reply-direct、x-code-viz-3d-reply-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（見方・構想の表明であり、主張監査の対象にしない）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/karpathy/status/2098777547265950015 、https://x.com/karpathy/status/2098781917076504752

### 2026-09-13: StackOverflow で学習させていればという回顧を述べた

- 要約: @rcx86 への返信で、StackOverflow で学習させることを思いついていれば、LLM がプロンプト可能な汎用 Q&A エンジンになると気づいたはずだった、という回顧を示した
- 原文引用: 引用なし（要約のみ）
- 情報源: x-stackoverflow-llm-reply-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（回顧・仮定の表明）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/karpathy/status/2098828290152944093

### 2026-09-22: 低遅延・単一トークン領域の潜在需要というパレート曲線の見解を示した

- 要約: @willdepue への返信で、ある種のモデルは LLM のパレート最適曲線上の一点であり、より高い知性への競争のために投資が不足していた領域（思考なし・単一トークン・低遅延で許容できる知性）に、大きな顕在化した潜在需要があったという見解を示した
- 原文引用: 引用なし（要約のみ）
- 情報源: x-pareto-latency-demand-reply-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（見解の表明であり、主張監査の対象にしない）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/karpathy/status/2102124533729955960

### 2026-09-23: 画像から GTA 的世界を構築する構想への愛好を示した

- 要約: @alexalbert__ への返信で、画像から GTA 的世界を作るアイデアへの愛好を示した。任意の画像・動画（例: 1906年サンフランシスコの有名な歴史的映像）から本格的なカスタム GTA を構築し、その世界に入って動き回るという構想であり、2026年8月の『指輪物語』three.js 実験の系譜に連なる関心である
- 原文引用: 引用なし（要約のみ）
- 情報源: x-gta-from-images-reply-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（構想への愛好の表明）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/karpathy/status/2102484651072016848

### 2026-09-26: AGI／ASI の用語法（GI／SI）について述べた

- 要約: @mitsuhiko への返信で、AGI が ASI を導くという用語法は10年来のほぼ標準的な用語であり、Artificial を落とせば（冗長で、よりクリーン）GI／SI になる、という用語上の主張を示した
- 原文引用: 引用なし（要約のみ）
- 情報源: x-gi-si-terminology-reply-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（用語法の主張であり、主張監査の対象にしない）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/karpathy/status/2103528977583546678

### 2026-10-02: LLM の出力を理解する作業への移行とその手法を示した

- 要約: 今後、言語モデルの出力を理解する作業に多くの時間を費やすことになるという主張と、そのための tips を長文で示した。説明は ASD-STE100（航空整備文書向けの統制言語）で書かせる、図や画像で作らせる、HTML で Web ページとして出させる、解説動画（3blue1brown 風、ElevenLabs の音声等）を生成させる、という手法である。結論として、LLM が定型作業を担い人の仕事は監視・理解へ上がること、知能とコードが豊富になる中で大規模・使い捨てのソフトウェア成果物を作る境界を押し広げるべきだという主張
- 原文引用: 引用なし（要約のみ）
- 情報源: x-understanding-llm-outputs-post-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（見通しと手法の表明であり、主張監査の対象にしない）
- 主張の状態: 新規
- メモ: 「書くこと」から「理解すること」への仕事の移行は、2026-01-27 の実践メモにおける comprehension debt の警戒（主張監査 c-026）と接続する。参照先: https://x.com/karpathy/status/2105819303471976479

### 2026-10-02: 「Land or Water?」評価が示す、インターネットの圧縮としての知識を論じた

- 要約: @celestepoasts の投稿（2026-09-25）を引用し、「Land or Water?」と緯度経度をテキストで与える評価に注目した。16,200回尋ねて画像化するとモデルは陸と水を知っており、それはインターネットを圧縮したことから来るという内容。@francchen への返信では、すべては大量のテキストを読んでテキストを予測することだけから来ており、画像はテキスト応答を2次元に並べる方法としてのみ関与している、と強調した
- 原文引用: 引用なし（要約のみ）
- 情報源: x-land-or-water-quote-direct、x-land-or-water-text-reply-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（評価への解釈の表明であり、主張監査の対象にしない）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/karpathy/status/2105909609487872075、https://x.com/karpathy/status/2105912048668590090

### 2026-10-05: AI への新規参入者の急増という心的モデルを示した

- 要約: @omarsar0 への返信で、現在の状況に対する本人の心的モデルを示した。今注目している人の99%以上は1年未満で AI 関連に乗り込んできたばかりであり、これは AI の古参（2026年以前、あるいは2012年以前からいる人々）には混乱のもとだ、という見方
- 原文引用: 引用なし（要約のみ）
- 情報源: x-ai-newcomers-reply-direct
- 出所の確かさ: 高（本人の返信をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（心的モデルの表明。99%以上という数値は本人の概算的な見方であり、主張監査の対象にしない）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/karpathy/status/2106806571321966793

### 2026-10-10: PhD 学生時代の取材対応（Jack Clark）を回顧した

- 要約: @TheStalwart への返信（画像添付1枚）で、PhD 学生時代にジャーナリストからの取材依頼は一定数あったが、一貫して返信したのは Jack Clark だけだったと回顧した。彼は実際に労力をかけ、学術論文を読み、良い技術的質問をした。そのような例は前にも後にも見ていないという。添付画像は2015年11月17日付の Jack Clark からのメール（自身の短編を題材に機械学習の未来等を取材したい旨）
- 原文引用: 引用なし（要約のみ）
- 情報源: x-jack-clark-interview-reply-direct
- 出所の確かさ: 高（本人の返信をログイン済みブラウザの詳細ページで直接確認。添付画像のメールも詳細ページで確認）
- 内容の裏付け: なし（本人の経歴の回顧であり、独立した照合は材料内に無い。検証可能な数値主張ではないため主張監査の対象にしない）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/karpathy/status/2108727132918841657

### 2026-10-12: LLM 能力の理解格差は鋭いファネルへ拡大した（2026-04-10 の主張の更新）

- 要約: 自身の2026-04-10の投稿を引用し、LLM 能力に関する共通理解の格差は「広がっている」と更新した。もはや二つの集団のすれ違いではなく鋭いファネル状であり、概算で約60億人（人口の約75%）は LLM をほとんど使ったことがなく、約10億人は表面的、約10億人は日常的、約1億人は本格的、約1,000万人は深く、約100万人が実際に構築している、という区分を示した。自分はファネル先端の人々と話すことが多く、彼らは能力の進歩が速すぎて社会が追いついていないと感じている、という主張
- 原文引用: 引用なし（要約のみ）
- 情報源: x-capability-funnel-quote-direct（4月の原主張は x-ai-capability-gap-quote-direct）
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: なし（ファネルの数値区分は本人の概算。主張監査 c-067）
- 主張の状態: 改訂された（対象: 2026-04-10 の「AI 能力の理解の格差が広がっている」という主張。「二つの集団のすれ違い」から「鋭いファネル」という形へ本人が自己更新した）
- メモ: 4月の投稿が引用した staysaasy の投稿は一文投稿で、リンクもカードも無く、「記事」は存在しないことが 2026-11-05 の棚卸しで確定した（従来の「記事は未開封」という記述は、前提自体の誤りとして訂正）。参照先: https://x.com/karpathy/status/2109361546505966046

### 2026-10-21: 2024年の自身の投稿を引用し「RL は今やちゃんと機能している」と評価した

- 要約: 2024-09-16 の自身の投稿（RL が適切に行われると、モデルは思考の連鎖で英語を話さなくなる、という内容）を引用し、「RL は今やちゃんと機能している」と短く評価した。2024年時点の自身の見立てに対する、2年後の自己評価である
- 原文引用: 引用なし（要約のみ）
- 情報源: x-rl-works-now-quote-direct
- 出所の確かさ: 高（本人の投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（自身の過去の見立てへの自己評価であり、主張監査の対象にしない）
- 主張の状態: 再確認された（対象: 2024-09-16 の自身の RL 観。機能するようになったという現時点の評価で裏づけた形）
- メモ: 参照先: https://x.com/karpathy/status/2112763753754485205

### 2026-10-30: 超加工食品への批判を述べた

- 要約: @TipOfTheBanana への返信で、超加工食品への批判を述べた。無限に保存の効く商品ペースト（精製糖／コーンスターチ、完全水素添加パーム油、脱脂大豆タンパク）へ急速に収束しつつあり、合成香料と着色料の殻で「食べているもの」の幻想を与えている、という内容
- 原文引用: 引用なし（要約のみ）
- 情報源: x-ultra-processed-food-reply-direct
- 出所の確かさ: 高（本人の返信をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（食品への見解の表明であり、主張監査の対象にしない）
- 主張の状態: 新規
- メモ: AI 本題から外れた生活面の見解だが、本人の見解として記録する。参照先: https://x.com/karpathy/status/2115848784664252756

### 2026-10-31: HackerTube を Claude に作らせた記録を公開した

- 要約: YouTube の推薦への不満から、HN で推薦された動画6,454本（約4万コメント、2007-2026、150トピック）を集めた自作の YouTube クローン hackertube.org を約2時間で構築した記録。編集追記によれば、既定の道具は Claude Code（Mac デスクトップ版）と Opus 5.5（Medium effort）とされ、『伝統的なエンジニアリングはもう何もしていない。Claude に話すだけ』と明記した。本人の手作業は Google Cloud の API キー作成、VPS 起動、ドメイン購入のみだったという。
- 原文引用: "I don't actually do anything resembling traditional engineering anymore"（編集追記の要旨の範囲での引用）
- 情報源: blog-bear-hackertube
- 出所の確かさ: 高（本人のブログの一次記録。ただしモデル名表記は本人申告の範囲）
- 内容の裏付け: なし（構築の数値とモデル名は本人申告。主張監査 c-017）
- 主張の状態: 再確認された（対象: AI コーディングへの全面的な移行という2025年の vibe coding 実践の延長）
- メモ: 参照先: https://karpathy.bearblog.dev/hacker-tube/ 、https://hackertube.org/

### 2026-11-02: 週末ハック「HackerTube」を X で発表し、制作方法を開示した

- 要約: 週末ハック「HackerTube」の発表（画像付き）。YouTube の推薦への不満から、Claude に Hacker News の20年分・4,300万件のコメントをフィルタさせ、繰り返し推薦される動画6,454本に絞った視聴サイト hackertube.org を公開した。所要は Opus 5.5 で約2時間。ログイン不要、動画中間の代表フレームをサムネイルにする、コメント分析データを zip で公開し自分の Claude に渡せる、HackerTube Longs 等。制作は Claude Code（Mac デスクトップアプリ）と Opus 5.5 Medium effort のみで、本人の手作業は Google Cloud の API キー作成・VPS 起動・ドメイン購入のみであり、更新・セキュリティ強化・デプロイ・最適化は Claude に任せたという。@eyadnour への返信で前処理の設計を開示した（4,300万件は URL・正規表現・スパム除去で大幅に絞り、残りのみ Sonnet＋CC Workflow（サブトークン使用）に送った。残った推薦コメントは親切で有益な性格だという観察）。@davegoldblatt への返信では、制作時に Claude へ投げたプロンプトそのもの（おはようの挨拶から始まり、HN で繰り返し推薦された動画に限定した YouTube 風サイトを作ってほしい、間違いはしないで、という趣旨の短い一文）を引用して開示した
- 原文引用: 引用なし（要約のみ）
- 情報源: x-hackertube-announce-direct、x-hackertube-preprocessing-reply-direct、x-hackertube-prompt-reply-direct、hackertube-org（構築の先行記録は blog-bear-hackertube）
- 出所の確かさ: 高（本人の投稿・返信をログイン済みブラウザの詳細ページで直接確認。成果物サイトも開封確認）
- 内容の裏付け: なし（母数4,300万件・約2時間・手作業の範囲等の数値は本人申告。成果物サイトの存在と掲載本数の表示は開封で一部確認。主張監査 c-068）
- 主張の状態: 再確認された（対象: 2026-10-31 のブログ記録（HackerTube の構築）。X での発表として裏づけた形）
- メモ: ブログ記録（2026-10-31）では HN コメント約4万件から6,454本とされていたが、X 発表では母数を4,300万件のコメントのフィルタと述べており、約4万件は推薦を含むコメント側の数と読める（主張監査 c-017・c-068）。参照先: https://x.com/karpathy/status/2116957135661945283、https://hackertube.org/

### 2026-11-02: 旧 arxiv sanity を維持負担で閉鎖した経緯を回顧し、alphaxiv への愛用を述べた

- 要約: @RagavanThurair への返信。旧 arxiv sanity への郷愁に対し、維持作業が多すぎて閉鎖せざるを得なかった（今日ならずっと楽だったはず）と、本人が運用していた論文推薦サービスの閉鎖の経緯を回顧した。同じ精神のものとして alphaxiv.org を愛用していると述べた
- 原文引用: 引用なし（要約のみ）
- 情報源: x-arxiv-sanity-reply-direct
- 出所の確かさ: 高（本人の返信をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: なし（閉鎖の事実と理由は本人の経歴の自己申告。主張監査 c-069）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/karpathy/status/2116979365242429721、https://www.alphaxiv.org/

### 2026-11-03: ブラウザ拡張を Claude Code に作らせる方法を提示した

- 要約: @pondorasti への返信。Claude Code に、動画中間のフレームをサムネイル表示しユーザー投稿版との切り替えトグル付きのブラウザ拡張を作ってデプロイさせる、という具体的な指示文を提示し、うまくいくと述べる方法提示。HackerTube のサムネイル設計（動画中間の代表フレーム）の応用にあたる
- 原文引用: 引用なし（要約のみ）
- 情報源: x-browser-extension-reply-direct
- 出所の確かさ: 高（本人の返信をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 対象外（方法の提示であり、主張監査の対象にしない）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/karpathy/status/2117431189074330032

### 2026-11-05: 1970年代のSFにおけるAI描写について返信した

- 要約: @shostekofsky への返信。2000年以前のSFのAI描写はおおむね正しくない（HAL等の反例はある）とし、1970年代頃の世界でAIを正しく描くには、当時の世界像からAI発明後の推移までを推論する複雑な考察が必要で、現在のAIを古い時代に挿入するのとは異なると述べた。インターネットの成立自体が複雑な経緯によるものであり、LLM型のAIを1970年代に成立させるにはインターネット・携帯電話・デジタルカメラ等の大量の学習データ源が先に必要だとした。
- 原文引用: 引用なし（要旨のみ）
- 情報源: x-sci-fi-ai-1970s-reply-direct
- 出所の確かさ: 高（本人の X 返信を直接確認）
- 内容の裏付け: なし（見立てと推論の表明。主張監査の対象外）
- 主張の状態: 新規
- メモ: 前方キャッチアップ初回実行（2026-11-05）での統合。定期実行の予定時刻（02:16 JST）より後の新規投稿だが初回 watermark（04:45 JST）より前のため、欠落防止の例外として統合した。参照先: https://x.com/karpathy/status/2118048337018712423

### 2026-11-08: TristanTube を発表し、Tristan Hume の YouTube チャンネル tier list を視聴サイト化した

- 要約: Tristan Hume が今週公開したお気に入り YouTube チャンネルの tier list 記事（2026-11-01）を受け、週末ハック「TristanTube」を発表。47K 本の超マニアックな動画を集めた視聴サイト karpathy.ai/tristan-tube/ を公開し、TV モード付きで気楽に視聴できるとした。Claude Code で 3 分で一発作成したという。11月2日の HackerTube 発表投稿を引用している
- 原文引用: 引用なし（要旨のみ）
- 情報源: x-tristantube-announce-direct
- 出所の確かさ: 高（本人の X 投稿をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 成果物サイトの存在は開封で確認（主張監査 c-073）
- 主張の状態: 新規
- メモ: 前方キャッチアップ（2026-11-08 02:17〜02:18 JST）での統合。リンク先は Tristan Hume の記事 https://thume.ca/2026/11/01/youtube-tier-list-2026/（情報源 thume-youtube-tier-list-2026）と本人の成果物サイト https://karpathy.ai/tristan-tube/（情報源 tristantube-site）。参照先: https://x.com/karpathy/status/2119114537442189652

### 2026-11-08: TristanTube の制作プロンプトを返信で開示した

- 要約: @valblavatnik からの「Prompt?」という問いに対し、TristanTube を作ったときに Claude Code へ投げたプロンプトをうろ覚えで再現して開示した。「Tristan のトップチャンネルへのリンクはこちら、動画の YouTube 風ビューアを作って。アバウトページ、ダークモード、気楽に見るための TV モードを追加して」という趣旨だったという。同日の TristanTube 発表（02:07 JST）の補足にあたる
- 原文引用: 引用なし（要旨のみ）
- 情報源: x-tristantube-prompt-reply-direct
- 出所の確かさ: 高（本人の X 返信をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: 本人申告のみ（主張監査 c-074）
- 主張の状態: 新規
- メモ: 前方キャッチアップ（2026-11-08 05:17〜05:28 JST の走査、05:29〜05:36 JST の詳細確認）での統合。本人は「Can't remember something like ...」と、うろ覚えであることを明言している。参照先: https://x.com/karpathy/status/2119130029699547594

### 2026-11-09: AI bot への対処として引用リツイートのコメントを読むコツを返信で提示した

- 要約: @nicbstme からの「AI bot が X を破壊している。コメントをほとんど見なくなった」という投稿への返信。アカウント規模が大きいほど bot の害がひどくなるとし、見つけたコツとして、フォロワー数 ~10K の「sweet spot」にあるアカウントの引用リツイートのコメントを読むことを挙げた
- 原文引用: 引用なし（要旨のみ）
- 情報源: x-ai-bots-quote-tweets-reply-direct
- 出所の確かさ: 高（本人の X 返信をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: なし（見立てと助言の表明。主張監査の対象外）
- 主張の状態: 新規
- メモ: 前方キャッチアップ（2026-11-09 08:17〜08:18 JST の走査、08:23〜08:24 JST の詳細確認）での統合。2026-11-09 14:23 JST に X 上で削除を確認（投稿ページが『このページは存在しません』を表示し、from:karpathy 検索にも出なくなった）。内容の記録は削除前の取得に基づく。参照先: https://x.com/karpathy/status/2119569027937063405

### 2026-11-26: 米国の実データを載せた Civilization 風ゲーム「USA Civ」を発表した

- 要約: Claude に米国の実データを載せた Civilization 風ゲームマップを作らせた週末ハック「USA Civ」を発表。Opus 5.5 が公開データをダウンロード・解析し、7時間・45K行のコードで完成したという。31の実データソース（Census、BEA、BLS、EIA、NOAA、USGS、DoD、NPS、FAA、FEMA 等）、100万超のタイル、11段階のズーム、27層。都市の入植・改善施設の建設・収穫・技術研究などができる完全にプレイアブルなゲームだとした。週の Claude 枠が半分しか残っていないので早めに楽しんでほしいと締めた。0:28の動画トレーラー付き
- 原文引用: 引用なし（要旨のみ）
- 情報源: x-usaciv-announce-direct、usaciv-site
- 出所の確かさ: 高（本人の X 投稿をログイン済みブラウザの詳細ページで直接確認。成果物サイトも開封確認）
- 内容の裏付け: 成果物サイトの存在は開封で確認（主張監査 c-075）
- 主張の状態: 新規
- メモ: 前方キャッチアップ（2026-11-26 16:21〜16:24 JST）での統合。リンク先は本人の成果物サイト https://karpathy.ai/usaciv/（情報源 usaciv-site）。参照先: https://x.com/karpathy/status/2125779541952246039

### 2026-11-28: 国全体の digital twin という考えを返信で提示した

- 要約: @shankar_aca によるインド版「BHARAT」（USA Civ に倣ったインドの Civilization 風ゲーム）の紹介投稿への返信。追加された新しいシステムを称賛し、より一般的に自分が夢中になっている考えとして「digital twin」（物理的な対象やシステムの動的な仮想モデル。工場を例に挙げた）を挙げ、この場合は国全体の digital twin だと述べた
- 原文引用: 引用なし（要旨のみ）
- 情報源: x-digital-twin-reply-direct
- 出所の確かさ: 高（本人の X 返信をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: なし（考えの表明。主張監査 c-076）
- 主張の状態: 新規
- メモ: 前方キャッチアップ（2026-11-28 16:21〜16:24 JST）での統合。参照先: https://x.com/karpathy/status/2126347015198302437

### 2026-12-23: 手続き生成アセットで全てをコードから作れるという見方を返信で示した

- 要約: @DanielZambrini の手続き生成アセットによるゲーム投稿への返信。完全に手続き生成のアセットでどこまで行けるかに驚いたとし、画像・音声・レンダリング・物理・アニメーションのすべてをコードから作れると述べた
- 原文引用: 引用なし（要旨のみ）
- 情報源: x-procedural-assets-reply-direct
- 出所の確かさ: 高（本人の X 返信をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: なし（経験に基づく見方の表明。主張監査 c-077）
- 主張の状態: 新規
- メモ: 前方キャッチアップ（2026-12-31 16:21〜16:27 JST、watermark 2026-12-19 16:21 JST 以降の走査）での統合。参照先: https://x.com/karpathy/status/2135415813972897808

### 2026-12-23: 初期の Twitter への郷愁と、投稿が減った理由を返信で説明した

- 要約: @Roseofwolf @DanielZambrini への返信。2009年にアカウントを始め、友人・同僚が読者で知人や知っている人との議論が楽しかった初期の Twitter への郷愁を述べた。現在の Twitter/X は main character／エンゲージメント稼ぎ／rage baiting の力学が強く、ボットが至る所にいて様子が大きく異なり、昔のインターネットが恋しいこと、それが以前ほど投稿しなくなった主な理由だと説明した。直前の返信では、投稿を複数削除した理由としてボットネット的な執拗なスパムを受けていたとも述べた
- 原文引用: 引用なし（要旨のみ）
- 情報源: x-miss-early-twitter-reply-direct、x-deleted-posts-spam-reply-direct
- 出所の確かさ: 高（本人の X 返信をログイン済みブラウザの詳細ページで直接確認）
- 内容の裏付け: なし（本人の経験と理由の自己申告。主張監査 c-078）
- 主張の状態: 再確認された（対象: 2026-11-09 の AI bot への対処の返信。bot の害への不満が、投稿削除と投稿頻度低下の理由として具体化した形）
- メモ: 前方キャッチアップ（2026-12-31 16:21〜16:27 JST）での統合。参照先: https://x.com/karpathy/status/2135423469009678683 、https://x.com/karpathy/status/2135417218179740080
