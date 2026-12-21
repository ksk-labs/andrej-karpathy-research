# feature map（機能地図）

このファイルは生成物である。生成は `scripts/generate_feature_map.py` がリポジトリの構造と README・docs から機械的に行う。手で編集しない。
再生成: `python3 scripts/generate_feature_map.py`、照合のみ: 同スクリプトに `--check`。
生成が決定的であるため、コードベースが変化したら再生成して差分を確認する（変化駆動）。あわせて日次確認（lauren-tan-toolstack-freshness-daily）が`--check` で鮮度を点検する。

- 対象リポジトリ: andrej-karpathy-research
- 収録ファイル数: 46

## 主要機能（README の節見出し）

- 正本（source of truth）（所在: README.md）
- 構成（所在: README.md）
- 信頼性の格付け（定義の正はこの節）（所在: README.md）
- 追跡（所在: README.md）
- 復元方法（所在: README.md）

## 機能の一覧（所在別）

### .github

| 機能名 | 所在 | 説明 |
| --- | --- | --- |
| actionlint.yaml | `.github/actionlint.yaml` | actionlint の設定。 |
| dependabot.yml | `.github/dependabot.yml` | Dependabot の設定 |
| checks.yml | `.github/workflows/checks.yml` | 検査ワークフロー |

### .pysa-models

| 機能名 | 所在 | 説明 |
| --- | --- | --- |
| models.pysa | `.pysa-models/models.pysa` | （説明の抽出対象外） |

### data

| 機能名 | 所在 | 説明 |
| --- | --- | --- |
| blog-ledger.jsonl | `data/blog-ledger.jsonl` | （説明の抽出対象外） |
| github-ledger.jsonl | `data/github-ledger.jsonl` | （説明の抽出対象外） |
| hf-ledger.jsonl | `data/hf-ledger.jsonl` | （説明の抽出対象外） |
| papers-ledger.jsonl | `data/papers-ledger.jsonl` | （説明の抽出対象外） |
| sources.json | `data/sources.json` | Andrej Karpathy 調査の情報源一覧。このファイルが単一の正であり、時系列記録（docs/timeline.md）からは id で参照する。格付け（grade）の定義の正は README.md の「信頼性の格付け」。各エントリは |
| videos-ledger.jsonl | `data/videos-ledger.jsonl` | （説明の抽出対象外） |
| x-ledger.jsonl | `data/x-ledger.jsonl` | （説明の抽出対象外） |

### docs

| 機能名 | 所在 | 説明 |
| --- | --- | --- |
| capture-conventions.md | `docs/capture-conventions.md` | 取得の共通規約（正本） |
| claims-audit.md | `docs/claims-audit.md` | 主張の監査：Andrej Karpathy 調査 |
| decision-record-template.md | `docs/decision-record-template.md` | 決定記録テンプレート |
| open-questions.md | `docs/open-questions.md` | 未解決の問い：Andrej Karpathy 調査 |
| project-record-template.md | `docs/project-record-template.md` | プロジェクト記録テンプレート |
| project-record.md | `docs/project-record.md` | プロジェクト記録：Andrej Karpathy 調査 |
| readme-template.md | `docs/readme-template.md` | <プロジェクト名> |
| release-qa-procedure.md | `docs/release-qa-procedure.md` | リリースと QA の自動化手順 |
| research-capture-template.md | `docs/research-capture-template.md` | 調査取得の雛形（research-capture-template） |
| research-report-template.md | `docs/research-report-template.md` | 調査レポートテンプレート |
| timeline.md | `docs/timeline.md` | 時系列記録：Andrej Karpathy |
| x-coverage.md | `docs/x-coverage.md` | X 調査の網羅状態：Andrej Karpathy（@karpathy） |
| x-sweep-procedure.md | `docs/x-sweep-procedure.md` | X 調査の手順（正本） |

### scripts

| 機能名 | 所在 | 説明 |
| --- | --- | --- |
| check-suppressions.sh | `scripts/check-suppressions.sh` | !/bin/sh |
| check_doc_accompaniment.py | `scripts/check_doc_accompaniment.py` | 差分連動の文書更新チェック（仕組みの変更に文書の同伴を求める機械検査）。 |
| check_line_counts.py | `scripts/check_line_counts.py` | ファイル行数の決定的チェック（読み手負荷の規約の機械検査）。 |
| check_x_ledger.py | `scripts/check_x_ledger.py` | 調査の台帳（JSONL）の検証。取得の共通規約（docs/capture-conventions.md）の |
| generate_feature_map.py | `scripts/generate_feature_map.py` | リポジトリの構造と README・docs から feature map（機能地図）を生成する。 |
| commit-msg | `scripts/hooks/commit-msg` | （説明の抽出対象外） |
| pre-commit | `scripts/hooks/pre-commit` | （説明の抽出対象外） |
| pre-push | `scripts/hooks/pre-push` | （説明の抽出対象外） |
| install-hooks.sh | `scripts/install-hooks.sh` | !/bin/sh |
| line-count-baseline.json | `scripts/line-count-baseline.json` | キー: exceptions, excluded, hard_cap, over_cap, soft_target, version |
| setup-env.sh | `scripts/setup-env.sh` | !/usr/bin/env bash |
| test_line_counts.py | `scripts/test_line_counts.py` | 行数チェック（scripts/check_line_counts.py）の恒常テスト。 |

### （ルート）

| 機能名 | 所在 | 説明 |
| --- | --- | --- |
| .editorconfig | `.editorconfig` | （説明の抽出対象外） |
| .env.example | `.env.example` | （説明の抽出対象外） |
| .gitignore | `.gitignore` | （説明の抽出対象外） |
| .pyre_configuration | `.pyre_configuration` | （説明の抽出対象外） |
| .python-version | `.python-version` | （説明の抽出対象外） |
| AGENTS.md | `AGENTS.md` | AGENTS.md（常駐命令）：Andrej Karpathy 調査 |
| CHANGELOG.md | `CHANGELOG.md` | 変更履歴 |
| README.md | `README.md` | andrej-karpathy-research |
| pyproject.toml | `pyproject.toml` | Python の標準ツール設定（ruff）。 |
| requirements.txt | `requirements.txt` | （説明の抽出対象外） |

## docs の見出し索引

- 取得の共通規約（正本）（所在: `docs/capture-conventions.md`）
- 主張の監査：Andrej Karpathy 調査（所在: `docs/claims-audit.md`）
- 決定記録テンプレート（所在: `docs/decision-record-template.md`）
- 未解決の問い：Andrej Karpathy 調査（所在: `docs/open-questions.md`）
- プロジェクト記録テンプレート（所在: `docs/project-record-template.md`）
- プロジェクト記録：Andrej Karpathy 調査（所在: `docs/project-record.md`）
- <プロジェクト名>（所在: `docs/readme-template.md`）
- リリースと QA の自動化手順（所在: `docs/release-qa-procedure.md`）
- 調査取得の雛形（research-capture-template）（所在: `docs/research-capture-template.md`）
- 調査レポートテンプレート（所在: `docs/research-report-template.md`）
- 時系列記録：Andrej Karpathy（所在: `docs/timeline.md`）
- X 調査の網羅状態：Andrej Karpathy（@karpathy）（所在: `docs/x-coverage.md`）
- X 調査の手順（正本）（所在: `docs/x-sweep-procedure.md`）
