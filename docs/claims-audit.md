# 主張の監査：Andrej Karpathy 調査

作成日: 2026-11-04（材料は `docs/timeline.md` と `data/sources.json`。この監査では新規の裏付け取得は行っていない。材料が増えたら再分類する）

## 目的

時系列記録（timeline）に含まれる検証可能な事実の主張（所属・役職・在籍時期、日付、件数などの数字、公開物の存在と内容）を抽出し、主張ごとに裏付けの状態を分類する。意見・比喩・教育観などの価値判断は対象外とする。材料の中に無いことは裏付けとして数えない。

## 分類の定義

- **独立裏付けあり**: 本人以外の独立した情報源（番組・会議・媒体の公式記録、プラットフォームのメタデータ、原典リポジトリの実物など）でも確認できる。
- **本人申告のみ**: 根拠が本人の発言・ブログ・自己紹介・本人のリポジトリ記述だけであり、独立した確認が材料内に無い。
- **第三者情報のみ**: 根拠が番組側の要約・説明文や第三者の記述だけであり、本人の一次発言も独立した公式記録も材料内に無い。
- **矛盾・揺れあり**: 材料の中で、同じ対象について食い違う数字・日付・時期が併存する。
- **検証不能**: 材料だけでは真偽を判定できない（未取得・未確認であることが材料自体に明記されている場合を含む）。

## 監査表

| # | 主張の要約 | timeline の日付・見出し | 根拠の情報源 id | 裏付けの状態 | 判定理由 | 今後検証するなら何を確認するか |
|---|---|---|---|---|---|---|
| 1 | 2015-2017 に OpenAI の研究科学者かつ創設メンバーだった | 2015-2017: OpenAI の創設メンバーとして在籍 | karpathy-ai | 本人申告のみ | 根拠は本人の公式サイトの経歴記述のみ | OpenAI 側の公式な沿革・当時の発表で確認する |
| 2 | 2017-2022 に Tesla の Director of AI として Autopilot の CV チームを率いた | 2017-2022: Tesla の Director of AI | karpathy-ai | 本人申告のみ | 同上。Tesla AI Day（2021）の登壇記録が独立裏付けの候補 | Tesla AI Day の公式記録で登壇と肩書を確認する |
| 3 | 2023-2024 に OpenAI へ復帰し midtraining と合成データの新チームを作った | 2023-2024: OpenAI へ復帰 | karpathy-ai | 本人申告のみ | 本人の公式サイトの記述のみ。在籍の区切り（いつの復帰でいつの退任か）は未確認 | 本人の X（2023-2024 の発表）と OpenAI 側の記録で確認する |
| 4 | LLM101n のリポジトリは 2024-05-27 に作成され、Eureka Labs の最初の製品である | 2024-05-27: LLM101n のリポジトリを公開 | github-karpathy-llm101n、eurekalabs-site | 独立裏付けあり | 作成日は GitHub のプラットフォームメタデータ、「最初の製品」は Eureka Labs 公式サイトの発表文で確認できる | 追加検証は不要（現況は oq-002） |
| 5 | 2024-07-16 に Eureka Labs の設立を発表した | 2024-07-16: Eureka Labs の設立を発表した | eurekalabs-site | 本人申告のみ | 発表の存在は公式サイトで確認できるが、会社としての実態（登記・体制）は材料内に無い | 会社側の公開情報や媒体の取材記事（格付け2）で確認する |
| 6 | nanochat は 2025-10-13 に公開され「100ドルで買える最良の ChatGPT」と説明されている | 2025-10-13: nanochat を公開した | github-karpathy-nanochat | 独立裏付けあり | 作成日と説明文は GitHub のプラットフォームメタデータで確認できる（性能の主張自体は対象外） | 追加検証は不要 |
| 7 | autoresearch は 2026-03-06 に公開され、本人のリポジトリで最大のスター数（99,212、2026-11-04 時点） | 2026-03-06: autoresearch を公開した | github-karpathy-autoresearch、github-karpathy | 独立裏付けあり | GitHub API で全 63 件の公開リポジトリのスター数を実測して照合した | 時点が変われば GitHub API で再取得する |
| 8 | 2026 年に Anthropic へ移籍した | （timeline 未掲載。oq-001 で保持） | wikipedia-karpathy | 第三者情報のみ | 根拠は第三者の記述のみで、本人の一次発信にも公式サイトにも現時点で現れていない。timeline には載せない | 本人の X と Anthropic 公式の発表で確認する（oq-001） |
| 9 | 2011年時点で CIFAR-10 の人間の精度は約94%（自ら400画像を分類した実測） | 2011-04-27: CIFAR-10 を自ら分類し、人間の精度は約94%と実測した | blog-ghio-cifar10 | 本人申告のみ | 根拠は本人の実験報告のみ。2015年の追記で本人が当時の予測（人間の精度が上限になる）の誤りを認めており、数値自体は当時の自己実測として保持する | 独立した人間の精度の実測研究（後の文献）があれば照合する |
| 10 | ILSVRC 2014 で人間の誤り率（top-5）は5.1%、GoogLeNet は6.8%だった | 2014-09-02: ImageNet で ConvNet と競い、人間の誤り率5.1%を計測した | blog-ghio-competing-convnet | 本人申告のみ | 根拠は本人の計測報告のみ。記事は本人の共著論文（arXiv）へリンクするが、材料内で論文側の数値は未照合 | 本人の ImageNet 人間精度の論文（arXiv）の数値と照合する |
| 11 | 『Software 2.0』の枠組みは本人が2017年に提唱し、2025年に検証可能性で拡張、2026年に Software 3.0 へ展開した（主張の系譜） | 2017-11-11、2025-11-17、2026-04-30 の各項目 | medium-software-2-0、blog-bear-verifiability、blog-bear-sequoia-ascent-2026 | 本人申告のみ | 系譜の各節点は本人の一次記事で確認できる（Verifiability は Software 2.0 への自己参照を明示）。ただし2026年の節点は LLM 生成の要約・transcript を本人が掲載したもので逐語ではない。Software 3.0 の原典（2025年の講演とされるもの）は第3チャンクで YC AI Startup School 講演と特定したが、音声確認は未了（oq-006、c-023） | 講演動画の音声確認（字幕取得を含む）で逐語を確定する |
| 12 | LeCun 1989 の再現で、訓練は約3,000倍高速化し（3日→約90秒）、テスト誤りは約60%削減（約5%→1.59%）できた | 2022-03-14: LeCun 1989 を再現し、『33年前と33年後』を論じた | blog-ghio-lecun1989 | 本人申告のみ | 根拠は本人の再現実験の報告のみ。再現コード（karpathy/lecun1989-repro）は情報源登録済みだが、数値の再実行による照合は未実施 | 再現リポジトリのコードと結果で数値を照合する（GitHub 精読チャンク） |
| 13 | MenuGen はコードの100%を Cursor+Claude が書き、本人が直接書いたコードは無い | 2025-04-27: vibe coding で MenuGen を本番公開した作業記録を公開した | blog-bear-vibe-menugen | 本人申告のみ | 根拠は本人の作業記録のみ | MenuGen のリポジトリやサービスの公開情報があれば照合する（非公開なら検証不能のまま） |
| 14 | HN time capsule の採点は930件の議論に対し930クエリで約58ドル・約1時間、サイト構築は Opus 4.5 で約3時間だった | 2025-12-10: 10年前の Hacker News 議論を LLM に後知恵採点させた | blog-bear-auto-grade-hn | 本人申告のみ | 根拠は本人の作業報告のみ。成果物のリポジトリ（karpathy/hn-time-capsule）は情報源登録の対象（GitHub 精読チャンクで登録予定） | リポジトリと公開ページ（karpathy.ai/hncapsule/）の件数表記と照合する |
| 15 | 『vibe coding』は本人が2025年2月の X 投稿で造語した | 2025-12-19: 『2025 LLM Year in Review』を公開した | blog-bear-year-in-review-2025 | 本人申告のみ | 本人の年次総括での明記のみ。原典とされる X 投稿の一次確認は X チャンクで行う | X チャンクで2025年2月の原投稿を確認する |
| 16 | microgpt は依存なし純 Python 200行で GPT の訓練と推論を行う | 2026-02-12: microgpt を公開した | blog-ghio-microgpt、github-gist-microgpt | 独立裏付けあり | 第3チャンクで gist の raw を取得して実測した。行数は splitlines 基準でちょうど200行（最終行に改行なし）、import は標準ライブラリのみ（os、math、random、urllib.request）で、記事の主張と一致した | 追加検証は不要（gist が更新されたら再実測する） |
| 17 | HackerTube は HN の約4万コメントから集めた6,454本の動画で構成され、構築は約2時間、道具は Claude Code と Opus 5.5（表記）が既定だった | 2026-10-31: HackerTube を Claude に作らせた記録を公開した | blog-bear-hackertube | 本人申告のみ | 根拠は本人の作業記録のみ。とくにモデル名表記（Opus 5.5、Medium effort）は材料内に独立裏付けが無く、実在するモデル名かは未確認のまま写した | hackertube.org の実ページで動画件数を数え、モデル名は提供元の公式発表で確認する |
| 18 | micrograd の autograd エンジンは約100行、神経網ライブラリは約50行 | 2020-04-13: micrograd を公開した | github-karpathy-micrograd | 本人申告のみ | 根拠は README の自己記述。コード実物は公開されているが行数の実測は未実施 | リポジトリの engine.py／nn.py を行数実測する |
| 19 | nanoGPT の train.py と model.py は各約300行で、GPT-2（124M）を 8xA100 で約4日で再現する | 2022-12-28: nanoGPT を公開した | github-karpathy-nanogpt | 本人申告のみ | 根拠は README の自己記述。2025-11 の更新で本人が旧式化と後継 nanochat を明示した点は README で直接確認した | コードの行数実測と、再現報告（Discussion 等）の照合 |
| 20 | llm.c は当時 PyTorch Nightly より約7%速く、CPU 参照実装は約1,000行 | 2024-04-08: llm.c を公開した | github-karpathy-llm-c | 本人申告のみ | 根拠は README の自己記述。速度比較の条件（モデル・ハードウェア）の詳細は材料内に無い | README のベンチマーク節と Discussion の再現報告で照合する |
| 21 | nanochat では GPT-2 級モデルを約48ドル（8xH100 で約2時間）で訓練でき、autoresearch のラウンドで time-to-GPT-2 が 1.80 時間（2026-03-09）から 1.65 時間（2026-03-14）へ改善した | 2025-10-13: nanochat を公開した、2026-03-06: autoresearch の README | github-karpathy-nanochat、github-karpathy-autoresearch | 本人申告のみ | 費用と時間は nanochat README のリーダーボード表（本人の記録）に基づく。コミットハッシュ付きで記録されているが、第三者による再現の確認は材料内に無い | speedrun の再現報告（Discussions、フォーク）で照合する |
| 22 | llm-council は 99% vibe coded された | 2025-11-22: llm-council を公開した | github-karpathy-llm-council | 本人申告のみ | 根拠は README の自己申告（"Vibe Code Alert" 節）。比率の測定方法は示されていない | 検証不能に近い申告として保持する（コミット履歴の著者情報では判別できない） |
| 23 | Software 3.0 は 2025-06-17 の YC AI Startup School 講演『Software Is Changing (Again)』で提唱された（定義: プロンプトが LLM をプログラムし、その言語は英語である） | 2025-06-17: YC 講演、2026-04-30: Sequoia 要約 | yc-software-is-changing-again、singjupost-software-3-0-transcript、blog-bear-sequoia-ascent-2026 | 本人申告のみ | 講演の実在は YC 公式チャンネルの動画で確認でき、定義の骨子は第三者書き起こし2件が一致し、本人の Sequoia 要約（2026-04-30）にも Software 3.0 が自らの概念として現れる。ただし講演動画の音声自体の確認は未了であり、逐語の正確さは書き起こし依存 | 講演動画の音声確認（字幕の取得を含む）を行い、定義の逐語を確定する |
| 24 | LLM101n の課程はまだ存在せず、リポジトリは準備ができるまでアーカイブされている | 2024-05-27: LLM101n のリポジトリを公開 | github-karpathy-llm101n | 独立裏付けあり | README の明記のほか、GitHub API で archived: true というプラットフォーム側の状態を確認した（2026-11-04） | 課程の公開が始まったら状態を更新する（oq-002） |
