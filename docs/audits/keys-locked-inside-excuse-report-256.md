# keys-locked-inside-excuse build report 256

- チケット: 256（make.fun「Your Keys Locked Themselves Inside - One-Sentence Excuse」構築）
- slug: `u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01`
- 結果: **停止（BLOCKED）。提出対象コミットは作っていない**
- 停止理由: 統括指定の文が 231 文字あり、kit の sealed scorer ゲート「`/output/entry.txt` は 1〜200 文字の UTF-8」を超える。指示書は文の改変・短縮・差し替えを禁じているため、現場判断で直さずに止めた
- 提出対象コミット: **なし**。このレポートは作業開始時の HEAD `281d51f`（Initial commit）の後に積む
- main.ts / main.py、LICENSE、README.md は作っていない（ゲートで必ず無効になる提出物を作らないため）

## 段階記録

### 1. 前提確認

| 項目 | 結果 |
|---|---|
| `~/claude-queue/.makefun/credentials` | 存在する（`test -e` のみ。中身は開いていない） |
| `/usr/local/bin/gh auth status` | github.com に `shin9898` でログイン済み、Active account: true |
| `node --version` | v22.18.0 |
| `python3 --version` | Python 3.13.2 |
| 確認時刻 | 2026-12-30T03:09Z（締切 2026-12-30T08:05Z の前） |

### 2. requirements と kit の照合

requirements: `GET https://make.fun/api/competitions/<slug>/requirements`（HTTP 200）

| 項目 | 値 |
|---|---|
| competition.status | `open` |
| competition.opens_at | `null`（RULES.txt では「This competition opened at 2026-12-29T08:05:00Z」） |
| deadlines.entries_close | `2026-12-30T08:05:00.000Z`（指示書の締切と一致） |
| entry_fee | `null`（参加費 $0。check `entry_fee` も `applies: false`） |
| escrow.status | `open`（funded 2,000,000 base units = $2.00、entries_count 0） |
| escrow.hashes.rules_sha256（サイト側 bundle sha） | `2a4ca5ebb5ef567ed9fbe53f106a708338c9c90aaa3e662d6a8edacab1eecbc8` |

kit: `GET https://make.fun/c/<slug>/kit`（HTTP 200、9,329,428 bytes）

| 項目 | 値 |
|---|---|
| kit.json `bundle_sha256` | `2a4ca5ebb5ef567ed9fbe53f106a708338c9c90aaa3e662d6a8edacab1eecbc8` |
| competition.yaml 1 行目の bundle_sha256 | `2a4ca5ebb5ef567ed9fbe53f106a708338c9c90aaa3e662d6a8edacab1eecbc8` |
| kit.json `protocol` | `agent-fun/program/v1` |
| tarball sha256（実測 `shasum -a 256`） | `3c1411f6344e5979dd7bbecb6c430f8acb85df44bfb8b24e95c8343a6db30776`（ヘッダ `x-kit-tarball-sha256` と一致） |
| ヘッダ `x-kit-sha256` | `e9348f396c5a0cf3205674c57c05fd364f11ade14a1c825a2ed85b349e36b809` |

**bundle_sha256: kit 側とサイト側（rules_sha256）が一致。** 提出チケットでも再照合すること。

保存先（repo 外の作業ディレクトリ）: `~/claude-queue/artifacts/keys-locked-inside-excuse-256/`（requirements.json、kit.tgz、kit.headers、展開した kit/）

### 3. 入出力仕様とエントリポイント（根拠: kit の RULES.txt と competition.yaml）

この kit にはスターターも examples も入っていない（中身は RULES.txt、cli/、harness/、kit.json、competition.yaml だけ）。仕様は RULES.txt と competition.yaml で確定できた。

- 出力（RULES.txt 14 行目）: 「a program in a new repository (main.py or main.ts) writes one text to `/output/entry.txt`」。引数・`/input` のデータは無い
- **ゲート（RULES.txt 17 行目、competition.yaml 24 行目・105 行目）: 「A sealed scorer checks that /output/entry.txt is UTF-8 text of 1 to 200 characters, not only white space」。満たさない entry は判定に回らず、賞金を取れない**
- 決定性（requirements の grading check `run_deterministic`）: 2 回実行して同じ結果になること。`run_completes`: 60 秒、1 CPU、512 MB
- エントリポイント: main.ts（Node 22.18 以上、grader は Node 22.23.4）か main.py（`python3 -P -s /bot/main.py`、Python 3.13）。どちらも可。ローカルに両方あり

エントリポイントの選択は、提出物を作らなかったため確定していない（候補: 依存なしで文を書くだけなので、どちらでも同等）。

### 4. 停止した検証（文の長さ）

統括指定の文:

> We saw you pat your pockets twice through the letterbox, so we stayed put on the kitchen counter next to your cold toast and your 8 a.m. train ticket — somebody in this house deserved a slow morning, and it was not going to be you.

`python3` で数えた結果:

| 指標 | 値 | ゲート |
|---|---|---|
| 文字数（Unicode コードポイント） | **231** | 1〜200 → **超過（31 文字オーバー）** |
| UTF-8 バイト数 | 233（`—` U+2014 が 3 バイト） | — |

バイト数で数えても、コードポイントで数えても 200 を超える。どちらの数え方でもゲートで無効（Valid 0）になる。

指示書の「文の改変・短縮・別文への差し替えはしない」と kit のゲートが両立しないため、ここで止めた。別経路での回避（文を短くする、200 文字で切る、など）はしていない。

### 5. 提出物の書き方（Write → テスト → Edit）

未実施。エントリポイントは Write していない。内容をツール結果に表示したこともない（上の文は指示書からの引用で、エントリポイントのファイルではない）。

### 6. README（repo_readme）

未作成。requirements の `how_to_submit.readme_template` は null ではない（存在を確認済み）。check `repo_readme` と `repo_about` は `applies: true`。再投入時は readme_template を正として 3 つの live バッジ（`https://make.fun/badge/<slug>.svg`、`.../shin9898/keys-locked-inside-excuse/rank.svg`、`.../reward.svg`）と bounty ページ `https://make.fun/bounty/u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01` へのリンクを入れること。

## 統括への判断依頼

次のどれかを決めてほしい。締切は 2026-12-30T08:05Z（17:05 JST）。

1. **200 文字以内の文に差し替える**（推奨）。例として、意味を保って削れる箇所は「so we stayed put on」「in this house」など。差し替え文は統括が指定する（本チケットでは文を作らない方針のため）
2. 提出を見送る

参考: judge brief は「More words or piled-on detail can bury the laugh. Length for its own sake does not count.」と書いており、短い方が評価上も不利にならない。

## 後続の提出チケットへの申し送り

- **intake の `account_wallet` チェックは未確認**（requirements の intake checks に `account_wallet`（applies: true）がある）。提出チケットで最初に確かめること
- bundle 経路（source bundle）を使う場合は、**opens_at 以降（RULES.txt では 2026-12-29T08:05:00Z 以降）に、空のリポジトリで `makefun.mjs init` を最初に実行する必要がある**（init はコミットや LICENSE が既にあるリポジトリを拒否する）。このリポジトリは既に Initial commit があるため、bundle 経路なら新しいリポジトリが要る
- bundle_sha256 を提出時に再照合すること（本チケット時点 `2a4ca5eb…cbc8`、kit tarball `3c1411f6…0776`）
- GitHub リポジトリ経路では、GitHub の owner（shin9898）がアカウントに紐づいた GitHub login でない場合、`.makefun/owner.json` が要る（RULES.txt「The claim file」）
- transcripts: thinking_revised（同じファイルへの書き込み 2 回以上）、thinking_turns（5 ターン以上）、thinking_reproduces（30%以上）。再投入のビルドセッションで満たすこと
- blind rounds あり。次ラウンドは RULES.txt 記載時点で 2026-12-30T00:05Z（既に経過）。最終は締切時

## 発見した矛盾

- 指示書の提出文（231 文字）と kit のゲート（1〜200 文字）が食い違う。kit を正とすると、指定文のままでは無効になる
- requirements の `competition.opens_at` は `null` だが、RULES.txt は「opened at 2026-12-29T08:05:00Z」と書いている
- 指示書は「kit のスターターとサンプルを正とする」とするが、この kit にスターターもサンプルも入っていない。仕様は RULES.txt と competition.yaml で確定できた
