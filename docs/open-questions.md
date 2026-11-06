# 未解決の問い：Andrej Karpathy 調査

分からないことを分からないまま放置せず、問いとして保持する台帳。解けたら「解決済み」へ移し、根拠（情報源 id と確認日）を書く。本調査と月次追跡のたびにここを確認し、新しい問いは随時追加する。

## 未解決

### oq-004: ブログの置き場の変遷（github.io、Medium、Bear）

- 問い: 本人のブログは karpathy.github.io（2011-）→ Medium（2018-01 に移行宣言）→ Bear blog（2024-09-）と移ったのか。github.io には 2026-02-12 にも新記事（microgpt）があり、単純な一方向の移行ではない。各置き場の使い分けを本人が説明しているか。
- 手がかり: github.io の一覧 23 件と Bear の一覧 13 件は 2026-11-04 に実測した。Medium の全件数は oq-006 で全8件と確定済み。
- 進展（2026-11-04、第2チャンク）: github.io 23件と Bear 13件の全件精読で、移行宣言（2018-01-20、blog-ghio-medium-notice）自体を確認した。宣言後も github.io には長編が載り続け（2019-04-25 訓練レシピ、2026-02-12 microgpt）、Bear は 2024-09-08 の記事から始まっているが、ブログ36件の範囲では Bear 開始の宣言や置き場の使い分けの説明は見つからなかった。つまり変遷は一方向の移行ではなく併用であり、残る問いは「使い分けを本人がどこか（X 等）で説明しているか」のみ。
- 進展（2026-11-05、第22チャンク）: 棚卸しでは、ブログ36件の精読範囲で使い分けの説明が見つからなかったことを再確認した。X 等での説明の有無は未確認のまま残る（2026年分の X 遡行では、ブログの置き場の使い分けを説明する投稿は確認されなかったが、X 全期間の網羅的な検索ではないため「無い」とは断定しない）。
- 進展（2026-11-05、棚卸し追加分）: 探索範囲を広げて再確認した。(1) Bear blog の最古記事「I love calculator」（2024-09-08）の全文を再確認したが、ブログの置き場・移行・新設への言及は一切ない（電卓の自己完結性を称えるエッセイのみ）。(2) Bear blog 開始の告知を、2024年9月ごろと2025年3月ごろの2つの時期について X の発信とブログ側の告知記事の両面からウェブ検索したが、見つからなかった。(3) 本人のメインサイト karpathy.ai を確認したが、ブログの置き場に関する説明はない。(4) インタビュー等で本人がブログ運営や置き場の選択について述べた一次情報も、検索範囲では見つからなかった（第三者プロフィールは変遷を列挙するのみ）。付随事実として、Bear blog のトップページと RSS フィードの自己紹介文は「Bear blog of Andrej Karpathy, AI researcher. Started March 2025.」であり、本人は Bear blog の開始を2025年3月と位置づけている。2025年3月に3本の記事が集中していることとも整合し、最古記事（2024-09-08）の日付は本人の日付設定によるものとみられる。ただしこれは開始時期の自己記載であり、github.io や Medium との使い分けの説明ではない。使い分けの説明そのものは依然として確認できない。
- 状態: 一部解決（併用であることはブログ精読で確定。使い分けの本人説明は、ブログ精読・X の告知検索（2024年9月と2025年3月の窓）・karpathy.ai・インタビュー等の探索範囲では見つからず、未確認のまま）

### oq-008: 論文書誌で本人と断定できないレコード（Semantic Scholar 由来）

- 問い: Semantic Scholar の本人の主プロフィール（authorId 2354728）に結びついたレコードのうち、次の4群は本人の著作か。同姓同名や誤帰属の可能性とあわせて確定できるか。(1) Challenges in Region-Specific Image Captioning: A Deep Learning Approach（Semantic Scholar の年表示は2021、著者16名中16番目）。(2) 2D Racing Game using Reinforcement Learning and Supervised Learning（2018、著者3名中3番目）。(3) CONVOLUTIONAL NEURAL NETWORKS（2016、著者5名中5番目。著者は Kovashka, Huang, Lazebnik, Fergus, Karpathy）。(4) 本人の UBC 修士期・Stanford 初期と時期とテーマが整合するプロジェクト報告らしき3件（Project Report: Sensorimotor Robust Walking（2010、単著）、Real-time Scalable Object Detection（2011、単著）、Scaling for Multimodal 3D Object Detection（2011、第2著者が「Stanford」と記録される破損あり））。
- 手がかり: デスク調査4（2026-11-05、.scratch/desk4-papers.md）で本人の論文17件を確定する過程で切り分けたもの。探した範囲は、Semantic Scholar の主プロフィール全37件の取得と共著者・所属・テーマによる本人判定、本人公式サイト karpathy.ai の publications 節（14件）との突き合わせ、曖昧なレコードについての arXiv 公式著者リスト・出版者ページ・大学リポジトリでの追加確認である。その範囲での所見は次のとおり。(1) は画像キャプション研究者の名簿状の著者構成で、ワークショップのチャレンジ報告等の可能性があるが、本人サイトに無く一次確認が取れなかった。(2) は共著者と文脈が本人の研究軌跡と結びつかず、本人サイトにも無い（同姓同名または誤帰属の可能性）。(3) は参考図書の章等の可能性がある顔ぶれだが、掲載元を特定できなかった。(4) は本人のコースプロジェクト報告等の可能性が高いが、一次資料で実在を確認できなかった。関連する書誌側の欠落として、Semantic Scholar の表示する論文数（38件）と実取得件数（37件）に1件の差があり、欠落分は同定できていない。また Google Scholar（本人が karpathy.ai からリンクしている）は自動取得の対象外としており、Scholar にのみ載る細かなレコード（講演要旨等）は未確認の範囲として残る。
- 状態: 未解決（2026-11-05、第26チャンクで登録。確定した17件は台帳 data/papers-ledger.jsonl と情報源へ登録済みであり、本問いは上記4群の帰属のみを扱う）

### oq-009: RE•WORK Deep Learning Summit 2016 の発表動画の個別 URL の特定

- 問い: RE•WORK Deep Learning Summit（San Francisco、2016-01-28〜29）での本人の発表『Recurrent Network Language Models for Dense Image Captioning』の録画は、RE•WORK の動画ハブ videos.re-work.co に置かれたが、その個別動画ページの直接 URL はどれか。特定できれば音声確認の対象になる。
- 手がかり: 主催者 RE•WORK の公式ブログ記事（2016-08-04、情報源 rework-dl-summit-2016-karpathy）が「発表とスライドを下の動画で見られる」と明記し、発表と録画の存在は確認できている。デスク調査3（2026-11-05）では、同ドメインの現行ページと Wayback の CDX 検索では該当ページを引けず、ブログ記事の埋め込み経由でのみ存在を確認した。
- 状態: 未解決（2026-11-06、第27チャンクで登録。URL が特定でき次第、音声確認を行い情報源と動画台帳の留保を解消する）

## 解決済み

### oq-010: CS231n Winter 2016 の L11〜L13 のうち Justin Johnson 担当の1講の特定（解決日: 2026-11-06、第28チャンク）

- 結論: Justin Johnson が担当したのは Lecture 12（Vf_-OkqbwPo）であり、Lecture 11（pA4BsUK3oP4）と Lecture 13（ByjaPdWXKJ4）は Andrej Karpathy 本人の担当である。これで全15講の帰属が揃った（本人10講: L02、L03、L04、L06、L07、L09、L10、L11、L13、L14。Justin Johnson 3講: L05、L08、L12。Fei-Fei Li 1講: L01。Jeff Dean 1講: L15）。
- 根拠: 追加音声調査3（2026-11-05、.scratch/audio3-cs231n-findings.md）。L11〜L13 の全編を faster-whisper で書き起こし、YouTube 公式字幕も全編取得して検索したうえで、L12 の講師が講義中（2,433.8〜2,459.5秒）に「約1週間前に自分が GitHub に上げたプロジェクト」として説明する Torch 製文字レベル言語モデルの構成（Python 製の前処理スクリプトで HDF5 へ変換し、訓練とサンプリングのスクリプトを持つ）が、jcjohnson/torch-rnn（GitHub API 実測で作成日時 2016-02-14、README の構成も一致）と一致することを確認した。本人の karpathy/char-rnn は作成が 2015-05-21 で「約1週間前」に当たらず、構成（HDF5 や Python 前処理を使わない）も一致しない。公式シラバス（cs231n.stanford.edu/2016/syllabus.html）で L12 は 2016-02-22 であり、torch-rnn の作成から8日で発言と整合する（講義内の事務連絡もシラバスと整合）。通常講義の担当は本人と Justin の2名のみであることが L01 の音声で確定済みのため、L11・L13 は消去法で本人となる。動画台帳の該当3エントリと情報源 cs231n-winter-2016 の note を更新済み。
- 留保: L11・L13 の本人帰属は消去法であり、この2講自体の音声に講師名への言及は全編（書き起こしと公式字幕の双方）を通じて無かった。結論の強さは L12 の特定（音声の自己言及、GitHub の作成日時、公式シラバスの日付の三点一致）に依存する。L05 の Justin 帰属は従来どおり推定のままであり、本問いの結論は L05 の判定に依存しない。話者判定は紹介・自己言及・文脈による判断であり、声紋等の機器的照合は行っていない。

### oq-001: 2026 年の Anthropic 移籍とする第三者情報の真否（解決日: 2026-11-05、第15チャンク）

- 結論: 第三者情報のとおり、本人は 2026 年 5 月に Anthropic へ加入した。2026-05-20 の本人の通常投稿（status 2056753169888334312）で、本人が個人的な近況報告（Personal update）として加入を発表した。これが本人の一次発信による確定である。
- 根拠: 情報源 x-anthropic-join-direct（2026-11-05 にログイン済みブラウザの詳細ページで直接確認。X 遡行 2026年5月分の統合）。経緯として、2026年1月分（投稿・返信31件）、2月分（全64件）、3月分（全81件）、4月分（全37件）の全範囲では、移籍や現在の所属への言及は一切無かった。5月分の走査（2026-11-05、browser-task:d3428d98）で 5月20日の発表投稿を回収し、初めて本人の言及を確認した。投稿では、LLM のフロンティアにおける今後数年は特に形成的な時期になること、チームへ加わり R&D に戻ることをとても楽しみにしていること、教育への情熱は深く持ち続けておりいずれ教育の仕事を再開する計画であることも述べている。主張監査には c-063 として追加した。
- 留保: 役職・担当の具体像（第三者情報にあった「事前学習研究のチームを率いる」という記述）は本人の投稿には含まれておらず、その部分は未確認のままである。Anthropic 公式の発表や公式サイト karpathy.ai の所属表記の更新も未確認であり、c-063 の裏付け状態は本人申告のみに留まる（今後の月次確認で表記の更新があれば照合する）。

### oq-003: X の投稿総数と 2026 年分の規模（解決日: 2026-11-04）

- 結論: @karpathy の投稿総数は約1万件（全期間、プロフィールの表示）。遡行対象である 2026 年分の件数と実質的な投稿の割合は、遡行の実測そのもので確定し、`docs/x-coverage.md` の月別表に記録する（手順として確定済みであり、未解決の問いとしては保持しない）。
- 根拠: 2026-11-04 にログイン済みブラウザ（@muse_ksk セッション）でプロフィールを直接確認した（情報源 x-karpathy）。表示名は Andrej Karpathy（認証バッジあり）、bio の表示なし、所属・リンク欄の表示なし、所在地は Earth、参加は 2009 年 4 月、フォロー中 1,145、フォロワー 442.5 万。固定投稿は確認できなかった（最上部は 11 月 2 日の通常投稿）。現在の所属の記述がプロフィールに無いことは oq-001 の手がかりとして記録した。
- 留保: 投稿数はプロフィール表示の概数（約1万件）であり、正確な総数ではない。@muse_ksk は未フォローである（前方キャッチアップ Cron が初回にフォローと投稿通知を設定する前提）。

### oq-007: autoresearch の位置づけと本人の説明（解決日: 2026-11-05、第13チャンク）

- 結論: autoresearch は、本人の位置づけでは「人間は program.md をプログラムし、エージェントが train.py を編集して自律研究を行い、成果は nanochat 本体へ還元される」仕組みであり、X での説明2件も詳細ページで直接確認してこの位置づけと一貫することを確定した。
- 根拠: README による位置づけは第3チャンクで確定済み。X の説明2件は 2026年3月分の遡行で確認した。status 2029701092347630069（2026-03-06）: nanochat の2時間学習と ClimbMix 切替、エージェント反復の報告（情報源 x-nanochat-gpt2-2hours-direct）。status 2031135152349524125（2026-03-10）: autoresearch が約2日で見つけた約20件の改善と depth=24 への転移、nanochat のコミット 6ed7d1d8 へのリンク（情報源 x-nanochat-commit-post-direct、github-nanochat-commit-6ed7d1d8。コミットのメッセージは GitHub API で確認し「All of these improvements were developed by Claude running autonomously over ~2 days using autoresearch」と投稿内容と一致した）。あわせて 2026-03-08 の発表投稿（情報源 x-autoresearch-announce-direct）と 2026-03-10 の引用投稿（情報源 x-autoresearch-link-quote-direct、レシピ／アイデアとしての位置づけ）も確認した。
- 留保: 数値の裏付けは主張監査 c-048〜c-053 の範囲（大半は本人申告のみ。train.py の630行のみ実測で独立裏付けあり）。

### oq-005: YouTube 本人チャンネルの動画の全件数と一覧の確定（解決日: 2026-11-04、第3チャンク）

- 結論: 本人チャンネル（@AndrejKarpathy、チャンネル ID UCXUPKJO5MZQN11PqgIvyuvQ）の動画タブの公開動画は全17件であり、一覧を確定した。
- 根拠: チャンネルページ（youtube.com/@AndrejKarpathy/videos）の初期データに『17 videos』の表示と17件の動画 ID・タイトルが含まれていることを 2026-11-04 に取得して確認した。うち15件は公式 RSS フィードの公開日時とも一致し、残り2件（Stable Diffusion の生成映像2件）は第三者集計の表示日（2022-08-16）を台帳に注記付きで記録した。第三者集計（developereducators-karpathy-channel）の17件とも一致する。全件を data/videos-ledger.jsonl に台帳化し、実質的な13件（講義・講演12件＋YC 講演1件）を個別の情報源として登録した。
- 留保（解消済みの経緯を含む）: 当初は動画タブの件数としての確定であり、Shorts やライブ配信タブが別に存在するかは確認していなかった。この点は 2026-11-05 の棚卸し追加分で、Invidious API（チャンネルの shorts／streams エンドポイント）により Shorts 0件・ライブ配信 0件・動画17件を確認し、留保は解消した（第23チャンクの実施記録にも同じ確認が記録されている）。各動画の内容精査（字幕・音声）は第22チャンク（2026-11-05）で完了した。

### oq-002: Eureka Labs と LLM101n の現況（解決日: 2026-11-05、第22チャンク）

- 問い: Eureka Labs は現在も活動しているか。LLM101n はどこまで公開され、デジタル／物理コホートは実施されたか。nanochat は LLM101n の到達点という本人の位置づけでよいか。
- 手がかり: 公式サイトは 2024-07-16 の発表文の形で確認できた（現在も同じ内容かは未確認）。GitHub 組織 EurekaLabsAI の公開リポジトリは 0 件で、教材の公開は個人アカウント側。
- 進展（2026-11-04、第3チャンク）: LLM101n リポジトリはアーカイブ済みであることを確定した。README は『this course does not yet exist. It is current being developed by Eureka Labs. Until it is ready I am archiving this repo』と明記し、GitHub API でも archived: true を確認した。シラバス全17章は公開されている。nanochat は README 上、LLM101n の到達点と明示されてはいないが、教育課程の実質的な後継実装として nanoGPT の後継に位置づけられている（nanoGPT README の 2025-11 更新）。Eureka Labs 自体の現在の活動状況とコホート実施の有無は未確認のまま。
- 進展（2026-11-05、第22チャンク）: 公式サイト https://eurekalabs.ai/ を 2026-11-05 に直接確認したところ、2024-07-16 の発表文のままで、「heads down building LLM101n」の文面を含み、発表後の更新やコホート実施の告知は無かった。会社の休止・閉鎖の公式発表も一次情報では確認できなかった。本人の 2026-05-20 の Anthropic 加入投稿では、教育への情熱を持ち続け「いずれ教育の仕事を再開する計画」と述べている。以上により、一次情報で確定できる範囲（LLM101n は未公開のままアーカイブされ、コホート実施の一次情報は無く、公式サイトは発表時のまま、閉鎖・休止の公式発表は無い）としては解決とする。会社登記等の私的側面は調査対象外であり、今後公式の発表があれば月次確認で拾う。
- 状態: 解決済み（確定範囲。2026-11-05、第22チャンク）

### oq-006: Medium の全記事と Software 3.0 の原典の所在（解決日: 2026-11-05、棚卸し追加分）

- 問い: Medium の記事は全何件か（2026-11-04 時点で少なくとも 8 件を確認）。また「Software 3.0」の原典はどこか（講演か、X の長文か、ブログか）。
- 結論: 問いの2点とも確定し、付随して未同定だった講演も特定した。(1) Medium は全8件で確定（公式 RSS の全文で確認）。(2) Software 3.0 の原典は 2025-06-17 の YC AI Startup School 講演『Software Is Changing (Again)』と特定し、2026-11-05 の動画音声確認で発言内容を音声そのものから確認した。(3) 講演棚卸しの過程で State of GPT との関係が未同定だった『The Future of AI Is a Graph』（動画 ID Rlk0GLRWwTI）は、State of GPT とは別講演であることが音声確認で確定し、イベントは TreeHacks 2023（Stanford、2023年2月17〜19日）の開会基調講演（2023年2月17日）と特定した。
- 手がかり: Medium プロフィールの一覧表示は 8 件まで確認できた。Software 2.0 は Medium（2017-11-11）が原典であることを確認済み。
- 進展（2026-11-04、第2チャンク）: Software 2.0（medium-software-2-0）と backprop 論（medium-backprop）は全文精読した。Medium のアーカイブページは到達できず、プロフィール一覧で確認できたのは8件のまま（残り6件は題名と抜粋のみ確認し、本文精読は未了）。Software 3.0 については、Sequoia Ascent 2026 の要約（blog-bear-sequoia-ascent-2026、2026-04-30）に定義の整理が載るが、これは LLM 生成の要約であり原典ではない。原典と目される講演の一次確認は YouTube チャンクで行う。
- 進展（2026-11-04、第3チャンク）: Medium は全8件で確定した。公式 RSS（medium.com/feed/@karpathy）が 2015-11-15 の最古記事から 2017-11-11 の Software 2.0 まで全8件の全文（content）を含んでおり、プロフィールで確認していた8件と一致した。残り6件は RSS の全文で精読し、個別の情報源として登録した（medium-vr、medium-iclr-arxiv-sanity、medium-trends-ml、medium-icml-stats、medium-alphago、medium-cs183c）。Software 3.0 の原典は 2025-06-17 の YC AI Startup School 講演『Software Is Changing (Again)』（Y Combinator 公式チャンネル、2025-06-19 公開）と特定した。ただし動画の音声自体の確認はしておらず、発言内容は第三者書き起こし2件の一致に依る（主張監査 c-023）。

- 進展（2026-11-04、第7チャンク）: Software 3.0 の発言内容について、書き起こしが計4件（singjupost、uListen、videotobe、pastebin）となり、定義部と骨子の文言が相互に一致することを確認した（主張監査 c-023 は独立裏付けありへ更新）。残る作業は音声の直接確認のみで、字幕取得経路の確保が課題として残る（2026-11-04 の精査で yt-dlp は YouTube のボットチェックにより遮断され、video.google.com の timedtext は到達不可だった）。また講演棚卸しの手がかりとして、blumify.io に『The Future of AI Is a Graph』（動画 ID Rlk0GLRWwTI、「OpenAI 復帰の1週間後」の講演とされる）の書き起こしがあり、State of GPT（Microsoft Build 2023）とは別物かどうか未同定のまま残る。
- 進展（2026-11-05、第22チャンク）: Software 3.0 の音声確認は完了した。2026-11-05 の動画音声確認で、音声そのものから定義部（202〜210秒）をはじめ骨子を直接確認し、情報源 yc-software-is-changing-again の格付けを3から1へ上げた（主張監査 c-023）。『The Future of AI Is a Graph』（動画 ID Rlk0GLRWwTI）と State of GPT（Microsoft Build 2023、動画 ID bZQun8Y4L2A）は別講演であることが音声確認で確定した。Rlk0GLRWwTI は、冒頭の自己紹介（Stanford での博士課程、OpenAI→Tesla→OpenAI 復帰「1週間前」）が音声で確認でき本人の講演であり、時期は OpenAI 復帰発表（2023年2月9日）から約1週間の 2023年2月中旬、会場は Stanford、形式は keynote と絞り込めた。ただしイベント名そのものへの言及は字幕・書き起こしの全文になく、特定には至っていない。候補として TreeHacks 2023（Stanford のハッカソン、2023年2月17〜19日開催。Devpost の公式ページで日程を確認）を未確認の手がかりとして記録するが、主催者側の一次確認が無いため断定しない。なお同動画の書き起こしにある「Scale のハッカソンで本人が審査した」という言及は講演内容の一部であり、会場の証拠ではないため候補の根拠にはしない。
- 進展（2026-11-05、棚卸し追加分）: 『The Future of AI Is a Graph』（動画 ID Rlk0GLRWwTI）のイベントを TreeHacks 2023 の開会基調講演（2023年2月17日、金曜夜。会場は Stanford の Huang Engineering Center）と特定した。根拠は The Stanford Daily の記事「TreeHacks attendance reaches new heights on back of AI excitement」（2023-02-22）が、同イベントの開会基調講演の講演者として本人を明記し、本人の発言として「The hottest new programming language is English.」と「I just love TreeHacks as an event.」を引用しており、動画の内容（Software 1.0/2.0/3.0、prompt engineering の職業化、attention のグラフ解釈、nanoGPT のウォークスルー）と一致すること、および時期（本人の OpenAI 復帰発表 2023-02-09 の約1週間後であり、冒頭の自己紹介「復帰して1週間」と整合）と会場の整合である。記事の存在・媒体・日付は Devpost 公式のプレスページでも確認した（記事の共著者の一人は TreeHacks 主催チームのメンバーと記事内に明記されている）。留保として、主催者の公式イベントページ（Devpost の treehacks-2023）の全文には講演者・keynote の記載が無く、TreeHacks 公式サイトの当時のアーカイブや公式 SNS の講演者告知もウェブ検索では見つからなかった。Daily 記事の全文は転載で確認した（末尾に The Stanford Daily への初出の明記あり）。また、Stanford で2023年2月に本人が keynote を行った他のイベントは探索範囲では見つからなかった。あわせて情報源 perfology-future-of-ai-graph の note、動画台帳の gist、時系列の該当項目を特定済みの記述へ訂正した。これにより本問いの未解決部分は無くなった。
- 留保: TreeHacks 2023 の特定は Stanford Daily の報道を中心とする裏付けであり、主催者側の公式記録による直接の確認ではない。Perfology Clips の切り抜きであること自体の編集・完全性の留保は、動画の格付けとして情報源の note に引き続き記録する。
- 状態: 解決済み（Medium は全8件で確定し、Software 3.0 は原典の特定と音声確認まで完了した。付随する『The Future of AI Is a Graph』のイベント特定も完了。2026-11-05、棚卸し追加分）
