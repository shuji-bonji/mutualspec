# ADR-0020: OKF（Open Knowledge Format）との関係: 正本は変えず、書き出し先の 1 つとして扱う

- 状態: Proposed
- 日付: 2026-12-07（起票）
- 関連: [ADR-0003](0003-single-source-module.md)、[ADR-0008](0008-deterministic-judgement.md)、[ADR-0012](0012-s1000d-as-profile.md)、[ADR-0017](0017-core-and-plugins.md)、[ADR-0019](0019-decision-loop-and-adr-plugin.md)、[14](../14-future-ingest-and-projection.md)、[13](../13-open-questions-and-risks.md) の Q-13

> [!NOTE]
> この ADR は、[ADR-0019](0019-decision-loop-and-adr-plugin.md) の「段階 1 の試行」の手順で起こした 2 件目の ADR である。「決定」と「結果」は採択するときに書く。
> 代替案の表にある「起票時の推奨」は LLM の提案であり、採否は所有者が決める（[ADR-0008](0008-deterministic-judgement.md)）。

## 状況

所有者は 2026-12-07 に、次の 2 つのどちらを進めるかを検討した。

- ISO/IEC/IEEE 29148・12207・15288 の内容を、OKF の形式に載せて表す構想
- MutualSpec を改善して進める案

OKF は、Google Cloud が 2026-06 に v0.1 を公開した形式である。知識を、YAML frontmatter を持つ Markdown ファイルのディレクトリ（バンドル）として表す。確認したのは v0.3 の仕様（[open-knowledge-format/open-knowledge-format](https://github.com/open-knowledge-format/open-knowledge-format) の `SPEC.md`、コミット `527e81a`、2026-12-07 に確認）である。以下の節番号は、この `SPEC.md` のものである。

OKF が決めていること（要点）:

| 項目 | 内容 | 節 |
|---|---|---|
| コンセプト | frontmatter に空でない `type` を持つ `.md` ファイル 1 つ。`type` が無い `.md` はコンセプトではなく、読む側は読み飛ばす | §3.2 |
| 必須の項目 | `type` だけ。値の一覧は登録しない。読む側は未知の `type` を受け入れなければならない | §4.1 |
| 任意の項目 | `title`、`description`、`resource`、`tags` | §4.1 |
| 出所 | `sources`（`resource`、`id`、`title`、`author` ほか）。本文の脚注のラベルを `sources[].id` に合わせて、主張ごとに出所を示す | §5.1 |
| 作成と確認 | `generated: { by, at }` と `verified: [{ by, at }]`。`verified[].at` が `generated.at` 以降のものだけを有効とし、`human:` の確認があれば human-reviewed とする | §5.2、§5.3 |
| 状態 | `status` は `draft` / `stable` / `deprecated`。一覧に無い値は `stable` として扱わず、現行の知識に絞る読み方では除外する | §5.4 |
| 置き換え | 古い側に `superseded_by`（新しい側へのパス）を書く。`status: deprecated` のときだけ意味を持つ | §5.4 |
| 関係 | Markdown のリンクと、パスを値に持つ項目だけが辺になる。辺に種類は無い。種類付きの関係は将来の版に先送りされている | §6.4、§12.2 |
| 行為者の書き方 | エージェントとツールは `<producer>/<version>`、それ以外は `<scheme>:<id>`（`human:`、`team:`、`process:`） | §7 |
| 拡張キー | どの階層にも足せる。読む側は未知のキーを理由に拒否してはならない。独自のキーは `x-<producer>-<name>` と名付けることが勧められている | §4.1 |
| 適合 | frontmatter が YAML のマッピングとして読めることと、`index.md`・`log.md` の形だけである | §11.1 |
| 版 | 1.0 より前は、マイナー版に破壊的変更が入りうる | §12 |

OKF は、内容が正しいかを判定する規則も、承認の手順も持たない。§1 は、型の一覧を固定しないこと、ドメイン固有のスキーマを置き換えないことを、目標に入れないものとして挙げている。

今の Spec Module の front matter（`schemas/module.schema.json`）を OKF の規定に当てると、次の食い違いがある（2026-12-07 に `schemas/` と `examples/uav-maintenance/` を確認）。

| # | 項目 | Spec Module | OKF | 起きること |
|---|---|---|---|---|
| 1 | `type` | 無い。`module.schema.json` は `additionalProperties: false` である | 必須 | 今の Spec Module は OKF のコンセプトとして扱われず、読み飛ばされる。`type` を足すと L0 の検証で落ちる |
| 2 | `status` | `draft` / `proposed` / `approved` / `deprecated` / `retired` | `draft` / `stable` / `deprecated` | `approved` は OKF の一覧に無い。承認済みのモジュールが、現行の知識に絞る読み方で除外される |
| 3 | `title` | 文字列、または言語コードをキーにしたオブジェクト（`localizedText`） | 表示名 | オブジェクトのときは、そのまま表示名として使えない |
| 4 | 1 行の要約 | `summary` | `description` | キー名が違う |
| 5 | 置き換え | 新しい側に `supersedes`（古い側の SMC） | 古い側に `superseded_by`（新しい側へのパス） | 向きが逆で、値の形も違う |
| 6 | 識別子 | SMC と要素 ID（[ADR-0004](0004-smc-and-element-ids.md)） | ファイルのパス（コンセプト ID） | OKF には、ファイルの中の要素（要求 1 件など）を指す識別子が無い |
| 7 | 関係 | `trace` の `derivesFrom` / `refines` / `satisfiedBy` / `verifiedBy` / `implementedBy` / `conflictsWith` | 種類の無いリンク | 種類を保つには拡張キーに書くことになる。OKF を読む側は拡張キーの中身を解釈しない |
| 8 | 行為者 | サンプルのループ記録は `@domain-owner`、`llm:drafter` と書いている | `human:<id>`、`<producer>/<version>` | `@domain-owner` は OKF のどちらの形にも当たらない。`llm:drafter` は人以外として扱われる |
| 9 | 未知のキー | L0 で拒否する | 読む側は拒否してはならない | 1 つのファイルで両方を満たすには、L0 を緩めることになる |

MutualSpec に無く、OKF にあるものは次のとおりである。

- モジュール単位の「誰が（どのモデルが）書き、誰がいつ確認したか」の項目。MutualSpec では、承認はループ記録の `gates[].approver` / `at` に、LLM に渡した Context Pack のモデルは `packs[].model` にある。どちらもループ単位であり、モジュール単位・要求単位の記録は無い。
- 書き換えたあとに確認し直していないことを、項目の比較だけで判定する規則（§5.3）。MutualSpec では `issue.inWork` と G1 がこれに当たる。
- 主張ごとの出所の示し方（脚注のラベルと `sources[].id`）。MutualSpec の要求の `source` は文字列の配列である。
- バンドルのライセンスの項目（`index.md` の `license`）。

OKF にあり、この ADR では扱わないものは、Attested Computation（§10）、`usage_count`、`stale_after` である。要求の `validUntil` と `stale_after` の対応は検討していない。

確認できていないことは次のとおりである。

- OKF リポジトリの検査スクリプト（`skills/okf-generate/scripts/validate.py`）に、サンプルを書き出した結果を通していない。食い違いの表は、仕様の本文を読んで作ったものである。
- OKF を読む側の実装（`skills/okf-consume`、Google Cloud の Knowledge Catalog）が、拡張キーと本文のフェンス付きコードブロックをどう扱うかは確かめていない。
- OKF リポジトリの README は、他の規格と併用するときの手引きを `usecases/<usecase>/` に置くと書いている。確認したコミットには `usecases/` が無かった。

## 判断基準

議論の前に固定する。各問いの案は、この基準で比べる。

| # | 基準 | 根拠 |
|---|---|---|
| C1 | 正本は 1 つである。同じ事実を 2 つの項目に書かせない | [ADR-0003](0003-single-source-module.md)、原則 P2 |
| C2 | 中核に足さない。足してよいのは、すべての利用に要り、判定が決定的で、外部ツールが要らないものだけである | [ADR-0017](0017-core-and-plugins.md) |
| C3 | 検証を緩めない。OKF の「未知のものを受け入れる」規則を、L0〜L4 の判定に持ち込まない | [ADR-0008](0008-deterministic-judgement.md) |
| C4 | OKF の版の変更に、正本と中核を追従させない | OKF §12（1.0 より前は破壊的変更が入りうる） |
| C5 | OKF を読む側が、承認済みの仕様を現行の知識として読める。SMC から元のモジュールへ辿れる | 組織や道具をまたいで仕様を渡すという目的 |
| C6 | 試行は、中核とスキーマを変えずに始められる | [ADR-0019](0019-decision-loop-and-adr-plugin.md) の C6 |

## 位置づけ（案）

```mermaid
flowchart TB
  ISO["ISO/IEC/IEEE 29148・15288・12207<br/>要求の階層と品質特性"]
  subgraph MS["MutualSpec"]
    direction TB
    CANON["正本: Spec Module<br/>front matter と型付き YAML ブロック"]
    LOOP["ループ記録と Git の履歴<br/>承認者・日時・モデル"]
    VAL["検証 L0〜L4 とゲート"]
  end
  EXP["書き出し（プラグイン）"]
  OKF["OKF バンドル<br/>type・status・generated・verified<br/>x-mutualspec-* の拡張キー"]
  READER["OKF を読む側<br/>他組織・他のエージェント基盤"]
  ISO -->|"検証ルールにする"| VAL
  CANON --> VAL
  CANON --> EXP
  LOOP --> EXP
  EXP -->|"一方向"| OKF
  OKF --> READER
```

## 決める問いと代替案

### D-1 OKF の位置づけ

| 案 | 内容 | 起票時の推奨 |
|---|---|---|
| a | 書き出し先の 1 つにする。正本の形式は変えない。書き出しはプラグインが行い、向きは正本から OKF への一方向である | 推奨。食い違い 1〜9 を書き出しの対応表で吸収でき、正本と L0 を変えない（C1、C2、C3、C4） |
| b | Spec Module を、そのまま OKF のコンセプトにもする。front matter に `type` などを足し、`status` の値を OKF に合わせる | 書き出しの手順が要らない。食い違い 1・2・9 のために中核のスキーマを変え、`status` を 2 通りに持つことになる（C1、C2、C3 に反する）。OKF の版が変わると正本を直すことになる（C4 に反する） |
| c | OKF を正本にする。要求の属性は frontmatter の拡張キーに書く | [ADR-0003](0003-single-source-module.md) を覆す。型付きブロックの JSON Schema による検証を、拡張キーに対して作り直すことになる。OKF を読む側は拡張キーを検査しない |
| d | 何もしない | 費用は掛からない。組織や道具をまたぐ受け渡しの形は未定義のまま残る |

### D-2 書き出す単位

| 案 | 内容 | 起票時の推奨 |
|---|---|---|
| a | 1 モジュール = 1 コンセプト。本文と型付き YAML ブロックは、そのまま本文に残す | 推奨（最初の試行）。SMC とパスが 1 対 1 になる。要求 1 件を OKF のリンクで指すことはできない |
| b | 1 要素（要求 1 件など）= 1 コンセプト | 要求ごとに `status`・`verified` を持て、リンクで辿れる。ファイル数が増え、要素 ID とパスの対応を決める必要がある |
| c | 両方を書き出す | 読む側の使い方に合わせられる。同じ内容が 2 か所に出る |

### D-3 `status` の写し方と、書き出す範囲

| 案 | 内容 | 起票時の推奨 |
|---|---|---|
| a | すべての状態を書き出す。`approved` は `stable`、`draft` と `proposed` は `draft`、`deprecated` と `retired` は `deprecated` に写す。元の値は拡張キーに残す | 下書きも外から見える。渡す相手が組織の外のときは、未承認の内容が出る |
| b | `approved`・`deprecated`・`retired` だけを書き出す。写し方は a と同じである | 推奨。承認していない内容を外に出さない。G1 を通っていない下書きは読む側に見えない |
| c | 写さない。`status` を出さず、元の値を拡張キーだけに書く | OKF は `status` が無いと `stable` として扱う（§5.4）。下書きが現行の知識として読まれる（C5 に反する） |

用語集の `visibility: published` を書き出す範囲の条件に使うかは、この問いに含めていない。

### D-4 作成と確認の記録（`generated` / `verified`）

| 案 | 内容 | 起票時の推奨 |
|---|---|---|
| a | 書き出すときに、ループ記録（`gates` の G1 の `approver` / `at`、`packs[].model`）と Git の履歴から導く。正本に項目を足さない | 推奨。同じ事実を 2 か所に持たない（C1、C2）。モデルの記録はループ単位なので、要求 1 件ごとの `generated.by` は導けない |
| b | Spec Module の front matter に `generated` / `verified` を足す | ファイル単体で読める。中核のスキーマを変え、ループ記録・Git の履歴と二重になる（C1、C2 に反する） |
| c | Change Proposal に、提案したエージェントとモデルの項目を足し、書き出しで `generated.by` に写す | 操作の単位で残り、要求管理ハンドブック 6.8 の推奨にも対応する。Change Proposal のスキーマを変える。a で足りないと分かってから検討する |

行為者の書き方（食い違い 8）は、ループ記録を変えず、書き出しで写す（例: `@domain-owner` を `human:domain-owner` にする）ことを a の前提にする。ループ記録の側を OKF の書き方に揃えるかは、試行で写しにくいと分かったときに問いとして足す。

### D-5 取り込み（OKF から MutualSpec へ）

| 案 | 内容 | 起票時の推奨 |
|---|---|---|
| a | 扱わない。要求の `source` に、OKF のコンセプトの URL やパスを文字列として書けるだけにする | 推奨。今のスキーマのままでできる（C6） |
| b | importer が OKF のバンドルを読み、Change Proposal を出す。正本へは G1 を通ってから入る（[14](../14-future-ingest-and-projection.md) §5 と同じ形） | 他組織の知識を要求の下書きにできる。作る範囲が広がる（[14](../14-future-ingest-and-projection.md) §7 の「範囲の膨張」） |

### D-6 決める時期と、Q-13 との関係

| 案 | 内容 | 起票時の推奨 |
|---|---|---|
| a | 位置づけ（D-1）だけを先に決める。書き出しを作るのは M1（検証の核）より後にし、時期は Q-13 と合わせて決める | 推奨。「OKF を正本にするか」の議論を繰り返さずに済む。M1 の範囲を広げない |
| b | Q-13（取り込みと投影を採るか）が決まるまで、この ADR も決めない | 判断を 1 回にまとめられる。その間、OKF との関係は未定のまま残る |
| c | M1 より前に書き出しを作る | 受け渡しを早く試せる。検証の核より先に周辺を作ることになる |

## 書き出すときの対応（案）

D-1 の a、D-2 の a、D-3 の b、D-4 の a を選んだ場合の対応である。試行で直す前提の下書きである。

| Spec Module・ループ記録 | OKF | 備考 |
|---|---|---|
| `kind` | `type` | 値の形は未決（例: `MutualSpec requirements`）。OKF は `type` の値を登録しない |
| `title` | `title` | オブジェクトのときは `language` の言語の値を使う |
| `summary` | `description` | |
| `tags` | `tags` | |
| `status` | `status` | D-3 の写し方。元の値は `x-mutualspec-status` |
| `smc` | `x-mutualspec-smc` | コンセプト ID はファイルのパスになる |
| `issue` | `x-mutualspec-issue` | |
| `context` | ディレクトリと `x-mutualspec-context` | |
| `owner` | `x-mutualspec-owner` | |
| `refs` | 本文の Markdown リンク | リンクにしないと OKF のグラフの辺にならない（§6.4）。本文に足す位置は未決 |
| `supersedes` | 古い側のコンセプトの `superseded_by` | 向きを逆にして書く |
| `trace` | 型付き YAML ブロックの中にそのまま残す | OKF を読む側は解釈しない。拡張キーにも出すかは未決 |
| 型付き YAML ブロック | 本文のフェンス付きコードブロック | OKF は中身を解釈しない |
| ループ記録の G1 の `approver` / `at` | `verified` | D-4。行為者の書き方を写す |
| ループ記録の `packs[].model`、Git の履歴 | `generated` | D-4 |
| リポジトリのライセンス | バンドルの `index.md` の `license` | SPDX の式で書く。仕様のライセンスをどこから取るかは未決 |

## 段階 1 の試行

採択の前に、D-1 の a を `examples/uav-maintenance` で試す。中核とスキーマは変えない。

1. 上の対応表に従って `examples/uav-maintenance/specs` を OKF のバンドルに書き出すスクリプトを `scripts/` に置く。参照チェッカー（`scripts/check-design.mjs`）と同じ扱いで、プラグイン API ができるまでの仮の置き場である。
2. 書き出したバンドルを、OKF リポジトリの `skills/okf-generate/scripts/validate.py` に通す。error と warning を記録する。
3. OKF を読む側（`skills/okf-consume`）で読み、承認済みの要求が現行の知識として出るか、SMC で元のモジュールを引けるかを確かめる。
4. 対応表で写せなかった項目と、読む側が使わなかった項目を記録する。

試行を終える条件は次のとおりである。

- サンプルのバンドルが `validate.py` で error 0 になった。
- 手順 3 の結果を記録した。
- D-2〜D-5 のうち、試行で必要だと分かったものだけを残した。

## 決定

未決である（状態は Proposed のまま）。所有者が選んだ案を、選んだ順に書く。

| 問い | 選んだ案 | 選んだ日 | 選んだことで決まること・残ること |
|---|---|---|---|

2026-12-07 の会話で、所有者は「正本は MutualSpec の Spec Module のままとし、OKF は書き出し先の 1 つとして後から接続する」という方向をよいと述べた。D-1 の a に当たるが、この表に書くのは、所有者がこの ADR の代替案を読んで選んだときである。

## 結果

採択するときに書く。
