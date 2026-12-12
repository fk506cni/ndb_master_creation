# ndb_master_creation
日本の診療報酬、薬価改定に対応したマスター作成プロジェクト  
Master creation with dictionary style supporting revisions over time in Japan.  

本研究は、日本の医療経済研究において、ある時点での薬価、診療報酬が利用しづらいという問題を解決するために実施されました。  
This research was conducted to solve the problem that it is difficult to use drug prices and medical fees at a certain point in medical economics research in Japan.  

医療情報基盤・診療報酬審査支払機構（旧 社会保険診療報酬支払基金。以下、基金）が公開する基本マスターを再帰的にダウンロードし、日にちに応じた薬価、診療報酬を与える辞書型の構造として再構成しています。  
We recursively download the basic master files published by 医療情報基盤・診療報酬審査支払機構 (formerly 社会保険診療報酬支払基金, "kikin") and rebuild them as a dictionary-type structure to obtain drug prices and medical fees according to the date.  

なお、マスターの改定が反映されるのは、マスターが公開された月の翌月2日、というルールに従って再構成しています（[価格の反映日](#価格の反映日--when-price-changes-are-applied)）。  
In addition, it is reconfigured according to the rule that a revision of the master is applied from the 2nd of the month following the month in which the master was published.  

各節は、日本語の後に英語を置いています。  
Each section is written in Japanese, followed by English.

## 2026-12 版（v202612）の主な変更 / Changes in v202612

2025-08 版までのデータやコードを使っていた方は、特に 1〜4 を確認してください。

1. **日ごとの JSON をリポジトリから外し、GitHub の Releases で配布します。** `output_iy/` などのフォルダは zip にして [Releases](https://github.com/fk506cni/ndb_master_creation/releases) に置いています（[データの入手](#データの入手--download)）。リポジトリには、ノートブックと表（`appendix/`）だけを置きます。
2. **リポジトリを作り直しました。** 日ごとの JSON を含まない小さなリポジトリになりました。以前の履歴は引き継いでいないので、以前に clone した方は `git pull` ではなく、clone し直してください。2025-08 版までのデータとコードは置いていません。必要な方は issue でご連絡ください。
3. **表の列名を、マスターの項番どおり 1 始まりにしました。** 旧版の列名は 0 始まり（`c0`、`c2` など。`cN` が項番 N+1）でした。`appendix/` の表の列名は「c＋項番＋英語名」（例: `c3_code`、`c17_generic`）です。旧版の列名で書いたコードは列が見つからずに止まるので、`appendix/column_map.csv`（`.xlsx`）の対応表（旧列名 `col_old` → 列名 `col_out`）で書き換えてください（[項番対応表](#項番対応表--column-names-and-item-numbers)）。
4. **特定器材の JSON のキーを変えました。** コードのキー `sicode` → `tocode`、`c20` → `c21_oxygen_category`、`c21` → `c22_material_type`、`c22` → `c23_price_cap`、`c29` → `c30_abolished_date`、`c32` → `c33_dpc_category`。医薬品と医科診療行為の JSON のキーは変わりません。
5. どの記録にも価格がないコードは、JSON の `point` が `null` になります。数値として扱う前に確かめてください（[タグと値の付け方](#タグと値の付け方--tags-and-values)）。
6. マスターを追加しました: 歯科診療行為（`ss`）、調剤行為（`cz`）、傷病名（`sy`・`syhb`・`syikou`）、修飾語（`zz`）。
7. `appendix/` の表は parquet・csv・xlsx で置きます（pkl は廃止）。
8. 取得元の組織名と URL が変わりました（`www.ssk.or.jp` → `www.hpdx.or.jp`）。

Users of data or code from the 2025-08 release or earlier should check items 1 to 4 in particular.

1. **The daily JSON files are no longer in the repository; they are distributed through GitHub Releases.** Folders such as `output_iy/` are provided as zip files in [Releases](https://github.com/fk506cni/ndb_master_creation/releases) ([Download](#データの入手--download)). The repository contains only the notebooks and the tables (`appendix/`).
2. **The repository was recreated.** It is now small because it does not contain the daily JSON files. The earlier history was not carried over, so if you cloned the repository before, please clone it again instead of running `git pull`. Data and code up to the 2025-08 release are not included. If you need them, please contact us through an issue.
3. **Column names in the tables now start from 1, following the item numbers of the master specification.** In earlier releases, column names were 0-based (`c0`, `c2`, ...; `cN` was item N+1). Columns in the tables in `appendix/` are named "c + item number + English name" (e.g. `c3_code`, `c17_generic`). Code written with the old names will stop because the columns are not found; please rewrite it using the mapping in `appendix/column_map.csv` (`.xlsx`) (old name `col_old` → name `col_out`) ([Column names and item numbers](#項番対応表--column-names-and-item-numbers)).
4. **The keys of the specific materials JSON files were changed.** Code key `sicode` → `tocode`, `c20` → `c21_oxygen_category`, `c21` → `c22_material_type`, `c22` → `c23_price_cap`, `c29` → `c30_abolished_date`, `c32` → `c33_dpc_category`. The keys of the drug and medical procedure JSON files have not changed.
5. For codes without a price in any record, `point` in the JSON files is `null`. Please check for this before treating the values as numbers ([Tags and values](#タグと値の付け方--tags-and-values)).
6. New masters: dental procedures (`ss`), dispensing (`cz`), disease names (`sy`, `syhb`, `syikou`) and modifiers (`zz`).
7. The tables in `appendix/` are provided in parquet, csv and xlsx (pkl is no longer provided).
8. The name and URL of the source organization have changed (`www.ssk.or.jp` → `www.hpdx.or.jp`).

## データの入手 / Download

### 日ごとの JSON（Releases） / Daily JSON files (Releases)

[Releases](https://github.com/fk506cni/ndb_master_creation/releases) の最新版（`v202612`）から、使うマスターの zip をダウンロードし、リポジトリのフォルダ（この README があるフォルダ）で展開してください。zip の中に `output_iy/` などのフォルダが入っているので、展開すると 2025-08 版までと同じ配置になります。

| ファイル | 内容 | JSON の数 | zip の大きさ | 展開後の大きさ |
|---|---|---|---|---|
| `output_iy.zip` | 医薬品 | 33,777 | 約 572MB | 約 13.9GB |
| `output_si.zip` | 医科診療行為 | 15,717 | 約 280MB | 約 6.6GB |
| `output_to.zip` | 特定器材 | 1,674 | 約 30MB | 約 711MB |
| `output_ss.zip` | 歯科診療行為 | 4,905 | 約 87MB | 約 2.0GB |
| `output_cz.zip` | 調剤行為 | 523 | 約 9MB | 約 215MB |
| `SHA256SUMS.txt` | zip の SHA-256 | | | |
| `manifest.json` | 版、対象期間、作成に使った commit、ファイルの数と大きさ、使った表、元データのファイルごとの SHA-256 など | | | |

- 全部を展開すると約 23.4GB、ファイル数は約 5.7 万になります。空き容量を確かめてから展開してください。
- zip は、Windows の標準の展開機能（エクスプローラーの「すべて展開」）でも扱える形式（ZIP64 なし、ファイル名は ASCII だけ）で作っています。展開先には、リポジトリのフォルダを指定してください（`output_iy.zip` から `output_iy\` が作られます）。
- 例（Linux。[GitHub CLI](https://cli.github.com/) を使う場合）は、この節の最後のコマンドのとおりです。GitHub CLI はログイン（`gh auth login`）が必要です。ログインしない場合は、[Releases](https://github.com/fk506cni/ndb_master_creation/releases) のページからダウンロードしてください。

Download the zip files of the masters you need from the latest release (`v202612`) in [Releases](https://github.com/fk506cni/ndb_master_creation/releases), and unzip them in the repository folder (the folder containing this README). Each zip file contains a folder such as `output_iy/`, so unzipping gives the same layout as in the 2025-08 release and earlier.

| File | Contents | JSON files | Zip size | Unzipped size |
|---|---|---|---|---|
| `output_iy.zip` | Drugs | 33,777 | about 572MB | about 13.9GB |
| `output_si.zip` | Medical procedures | 15,717 | about 280MB | about 6.6GB |
| `output_to.zip` | Specific materials | 1,674 | about 30MB | about 711MB |
| `output_ss.zip` | Dental procedures | 4,905 | about 87MB | about 2.0GB |
| `output_cz.zip` | Dispensing | 523 | about 9MB | about 215MB |
| `SHA256SUMS.txt` | SHA-256 of the zip files | | | |
| `manifest.json` | Release, data period, commit used, numbers and sizes of files, tables used, SHA-256 of each source file, etc. | | | |

- Unzipping all of them takes about 23.4GB and about 57,000 files. Please check the free space before unzipping.
- The zip files are made in a format that the standard Windows extraction (Extract All in File Explorer) can handle (no ZIP64, ASCII file names only). Choose the repository folder as the destination (`output_iy.zip` creates `output_iy\`).
- An example (Linux, with [GitHub CLI](https://cli.github.com/)) is shown in the commands below. GitHub CLI requires login (`gh auth login`). Without login, please download the files from the [Releases](https://github.com/fk506cni/ndb_master_creation/releases) page.

```bash
git clone https://github.com/fk506cni/ndb_master_creation
cd ndb_master_creation
gh release download v202612 -p output_iy.zip -p SHA256SUMS.txt
sha256sum -c --ignore-missing SHA256SUMS.txt
unzip output_iy.zip
```

### 表（`appendix/`） / Tables (`appendix/`)

期間表・メタ表などは、リポジトリの `appendix/` に置いています（[appendix の表](#appendix-の表--tables-in-appendix)）。表は zip にしていません。ファイル名の末尾は作成した時刻で、版ごとに変わります。

The tables, such as the period tables and meta tables, are in `appendix/` in the repository ([Tables in appendix](#appendix-の表--tables-in-appendix)). They are not zipped. The end of each file name is the time the file was created, and it changes with each release.

## マスターと出力 / Masters and outputs

| マスター | 元データ | 出力名 | ノートブック | 日ごとの JSON（コードのキー） | `appendix/` の表 | コード数 |
|---|---|---|---|---|---|---|
| 医薬品 | `y` | `iy` | `step3_iy` | `output_iy/iycode_<コード>_<時刻>.json`（`drugcode`） | `dfspan_iy`・`dfmeta_iy` | 33,777 |
| 医科診療行為 | `s` | `si` | `step4_si` | `output_si/sicode_…`（`sicode`） | `dfspan_si`・`dfmeta_si` | 15,717 |
| 特定器材 | `t` | `to` | `step5_to` | `output_to/tocode_…`（`tocode`） | `dfspan_to`・`dfmeta_to` | 1,674 |
| 歯科診療行為 | `h` | `ss` | `step8_ss` | `output_ss/sscode_…`（`sscode`） | `dfspan_ss`・`dfmeta_ss` | 4,905 |
| 調剤行為 | `m` | `cz` | `step9_cz` | `output_cz/czcode_…`（`czcode`） | `dfspan_cz`・`dfmeta_cz` | 523 |
| 傷病名 | `b` | `sy` | `step10_sy` | なし | `dfmeta_sy`・`dfdiff_sy` | 27,892 |
| 旧傷病名 | `hb` | `syhb` | `step10_sy` | なし | `dfmeta_syhb`・`dfdiff_syhb` | 8,048 |
| 傷病名の移行対応 | `ikou` | `syikou` | `step10_sy` | なし | `dfmeta_syikou`・`dfdiff_syikou` | 8,048 |
| 修飾語 | `z` | `zz` | `step11_zz` | なし | `dfmeta_zz`・`dfdiff_zz` | 2,390 |

- 対象期間は 2010-01-01〜2026-10-31（6,148 日）です。元データは 2026-12-06 に取得し、2026-11-01 より前に公開されたファイルを使っています。
- 出力名は、レセプト電算処理システムのレコード識別情報に合わせています（医薬品 IY、診療行為 SI、特定器材 TO、歯科診療行為 SS、調剤行為 CZ、傷病名 SY）。調剤行為のコードは、レセプトでは CZ（調剤情報）のほか、KI（基本料・薬学管理料）にも記録されます。修飾語には独立したレコードがなく、傷病名のレコード（SY）の中に記録されます。
- 歯科診療行為は、基本テーブル（`h_*.csv`）だけを処理しています（`h-2`〜`h-10` の関連テーブルは対象外）。
- コメント、訪問看護療養費、歯式、電子点数表（補助・包括・背反・算定回数テーブル）は対象外です。
- メタ表（`dfmeta_*`）には、期間表・JSON にないコードも載っています。対象期間の後に反映される新しいコード（医薬品 1,036、医科診療行為 2。2026-10 に公開）と、どの記録にも点数がない歯科診療行為の 42 コード（2012 年の改定のファイルに廃止の行だけがある）です。
- どの記録にも点数がない医科診療行為の 87 コード（多くは 2012 年の改定のファイルに廃止の行だけがある）は、どの表にも JSON にも入れていません。

| Master | Source | Output name | Notebook | Daily JSON (code key) | Tables in `appendix/` | Codes |
|---|---|---|---|---|---|---|
| Drugs | `y` | `iy` | `step3_iy` | `output_iy/iycode_<code>_<time>.json` (`drugcode`) | `dfspan_iy`, `dfmeta_iy` | 33,777 |
| Medical procedures | `s` | `si` | `step4_si` | `output_si/sicode_…` (`sicode`) | `dfspan_si`, `dfmeta_si` | 15,717 |
| Specific materials | `t` | `to` | `step5_to` | `output_to/tocode_…` (`tocode`) | `dfspan_to`, `dfmeta_to` | 1,674 |
| Dental procedures | `h` | `ss` | `step8_ss` | `output_ss/sscode_…` (`sscode`) | `dfspan_ss`, `dfmeta_ss` | 4,905 |
| Dispensing | `m` | `cz` | `step9_cz` | `output_cz/czcode_…` (`czcode`) | `dfspan_cz`, `dfmeta_cz` | 523 |
| Disease names | `b` | `sy` | `step10_sy` | none | `dfmeta_sy`, `dfdiff_sy` | 27,892 |
| Abolished disease names | `hb` | `syhb` | `step10_sy` | none | `dfmeta_syhb`, `dfdiff_syhb` | 8,048 |
| Disease name transitions | `ikou` | `syikou` | `step10_sy` | none | `dfmeta_syikou`, `dfdiff_syikou` | 8,048 |
| Modifiers | `z` | `zz` | `step11_zz` | none | `dfmeta_zz`, `dfdiff_zz` | 2,390 |

- The data period is 2010-01-01 to 2026-10-31 (6,148 days). The source files were downloaded on 2026-12-06, and the files published before 2026-11-01 are used.
- The output names follow the record identifiers of the electronic claims (receipt) system: drugs IY, medical procedures SI, specific materials TO, dental procedures SS, dispensing CZ and disease names SY. Dispensing codes are recorded not only in CZ (dispensing information) records but also in KI (basic fees and pharmaceutical management fees) records. Modifiers have no record of their own and are recorded within the disease name record (SY).
- For dental procedures, only the basic table (`h_*.csv`) is processed (the related tables `h-2` to `h-10` are not).
- Comments, home-visit nursing fees, tooth notation and the electronic fee tables (auxiliary, inclusive, mutually exclusive and calculation count tables) are not covered.
- The meta tables (`dfmeta_*`) also contain codes that are not in the period tables or the JSON files: new codes that are applied after the data period (1,036 drugs and 2 medical procedures, published in 2026-10) and 42 dental procedure codes without points in any record (the 2012 revision files contain only their abolition rows).
- 87 medical procedure codes without points in any record (for most of them, the 2012 revision files contain only their abolition rows) are in neither the tables nor the JSON files.

## 日ごとの JSON の形式 / Format of the daily JSON files

1 コード 1 ファイルです。例（医科診療行為。実際のファイルは字下げされています）:

```json
{
  "sicode": 111000110, "name": "初診料", "pointlabel": 3.0,
  "ctn_1": 1, "ctn_2": 1, "ctn_3": 0, "ctn_4": 0, "ctn_5": 1,
  "dt_start": "2010-01-01", "dt_end": "2026-10-31",
  "dt": {
    "2010-01-01": {"tag": "bdm", "point": 270.0},
    "...": "...",
    "2026-10-31": {"tag": "ws", "point": 291.0}
  }
}
```

- `dt` は、対象期間の 1 日ごとに 1 要素（6,148 要素）です。`tag` は[タグ](#タグと値の付け方--tags-and-values)、`point` はその日の価格です。
- コードと `dt_start`・`dt_end` 以外のキーは、そのコードの最も新しい記録の値（メタ表と同じ）です。日によって変わりません。

| マスター | `point` | `pointlabel` | ほかのキー（括弧内は項番） |
|---|---|---|---|
| 医薬品 | 薬価（円）。金額種別 4 は 10 で割り、5 は 10 を掛けた値。金額種別 3（薬剤使用量省略。歯科に限る）と 7（減点）の品目は、マスターの値のまま（7 はどれも 0） | なし | `name`（5 漢字名称）、`unit`（10 単位）、`cat_for_mental`（14 麻薬・毒薬・覚醒剤原料・向精神薬）、`cat_neuro_break`（15 神経破壊剤）、`cat_bio`（16 生物学的製剤）、`cat_generic`（17 後発品）、`nplcode`（32 薬価基準収載医薬品コード）。値がない項目は 999（名称と単位は `"NA"`） |
| 医科診療行為 | 新又は現点数（12）の値。点数識別によって、点数・金額・割合などの意味が変わる | 点数識別（11） | `name`（5 省略漢字名称）、`ctn_1`〜`ctn_5`（90〜94 コード表用番号） |
| 特定器材 | 新又は現金額（12）の値 | 金額種別（11） | `name`（5 漢字名称）、`c21_oxygen_category`、`c22_material_type`、`c23_price_cap`、`c30_abolished_date`（30 廃止年月日。`"20180331"` の形の文字列で、廃止されていないときは空の文字列）、`c33_dpc_category` |
| 歯科診療行為 | 新又は現点数（12）の値 | 点数等識別（11） | `name`（10 省略名称）、`c9_basic_name`、`c4_notice_category`・`c5_notice_number`・`c6_notice_branch`・`c7_notice_item`（告示番号） |
| 調剤行為 | 新又は現点数（12）を 100 で割った値（元データは 100 倍の値） | 点数識別（10） | `name`（5 漢字名称）、`c11_quantity_calc_flag`、`c13_step_calc_flag`、`c63_code_table_number` |

- 医薬品以外は、`point` に点数識別（金額種別）を当てはめていません。点数識別の意味（1: 金額、3: 点数（プラス）、5: %加算 など）は、基金の基本マスターの使用説明書で確かめ、目的に応じて処理してください。期間ごとの点数識別は期間表の `pointlab` にあります。
- JSON を変化点だけの辞書にして日付から値を引く例が、`note/step6_rangedict.ipynb`（Python）と `note/step7_rangedict_julia.ipynb`（Julia）にあります。

There is one file per code (see the example above: medical procedures; the actual files are indented).

- `dt` has one element for each day of the data period (6,148 elements). `tag` is the [tag](#タグと値の付け方--tags-and-values), and `point` is the price on that day.
- The keys other than the code, `dt_start` and `dt_end` hold the values of the latest record of the code (the same as in the meta table). They do not change by day.

| Master | `point` | `pointlabel` | Other keys (item numbers in parentheses) |
|---|---|---|---|
| Drugs | Drug price (yen). For amount type 4 the value is divided by 10, and for amount type 5 it is multiplied by 10. Items with amount type 3 (omission of the amount used; dental only) or 7 (point deduction) hold the value in the master as it is (0 for all items of type 7) | none | `name` (5 name), `unit` (10 unit), `cat_for_mental` (14 narcotics, poisons, stimulant raw materials and psychotropics), `cat_neuro_break` (15 neurolytic agents), `cat_bio` (16 biological products), `cat_generic` (17 generic drugs), `nplcode` (32 NHI drug price list code). Missing items are 999 (`"NA"` for the name and the unit) |
| Medical procedures | Value of the new or current points (12). Its meaning (points, amount, percentage, etc.) depends on the point type | point type (11) | `name` (5 abbreviated name), `ctn_1` to `ctn_5` (90–94 code table numbers) |
| Specific materials | Value of the new or current amount (12) | amount type (11) | `name` (5 name), `c21_oxygen_category`, `c22_material_type`, `c23_price_cap`, `c30_abolished_date` (30 abolition date; a string such as `"20180331"`, or an empty string if not abolished), `c33_dpc_category` |
| Dental procedures | Value of the new or current points (12) | point type (11) | `name` (10 abbreviated name), `c9_basic_name`, `c4_notice_category`, `c5_notice_number`, `c6_notice_branch`, `c7_notice_item` (notice numbers) |
| Dispensing | Value of the new or current points (12) divided by 100 (the source data hold 100 times the value) | point type (10) | `name` (5 name), `c11_quantity_calc_flag`, `c13_step_calc_flag`, `c63_code_table_number` |

- Except for drugs, the point type (amount type) is not applied to `point`. Please check the meaning of the point type (1: amount, 3: points (plus), 5: percentage addition, etc.) in the manual of the basic masters published by kikin, and process the values for your purpose. The point type for each period is in `pointlab` of the period table.
- Examples that turn a JSON file into a dictionary of change points and look up values by date are in `note/step6_rangedict.ipynb` (Python) and `note/step7_rangedict_julia.ipynb` (Julia).

## タグと値の付け方 / Tags and values

各日の値には、次のタグが付いています。

| タグ | 意味 | 値 |
|---|---|---|
| `bdm`（before digital master） | そのコードの最初の記録より前の期間（最初の記録が新規でないコード）。多くは最も古いマスターより前の期間で、それより前の値はマスターからは分からない | 最も古い記録の価格。医薬品は、旧価格（項番 24・25）に値があればその値。最初の記録に価格がない（医薬品は旧価格が 0 の場合も）ときは、最も古い既知の価格 |
| `bsl`（before sale） | 新規に収載される前の期間 | 新規の記録の価格 |
| `ws`（within sale） | マスターに載っている期間 | マスターの価格 |
| `aes`（after end of sale） | 廃止・抹消が反映された後の期間 | 廃止の記録の価格。0 または空のときは、直前の区間の価格 |

- `bdm`・`bsl`・`aes` の期間に、そのコードが実際に使えたかどうかはマスターからは分かりません。値は利用の便宜のために付けたものです。集計では、タグで区別してください。
- 2023-04 に新設された調剤行為の 12 コード（地域支援体制加算）は、処理に使うファイルに新規の記録がないため、新設前の期間も `bdm` です。
- どの記録にも価格がないコード（医薬品の 4 コード）は、`point` が `null`（Python では `None`）です。
- 抹消（変更区分 1）は、廃止（変更区分 9）と同じに扱います（例: 医科診療行為 113708510 は、2026-04-01 に公開された抹消により 2026-05-02 から `aes`）。
- `ws` は、廃止・抹消の記録が反映されるまで続きます。記録がないまま基金のファイルに載らなくなり、`ws` のままのコードも少数あります。廃止の後に再び収載されたコードは、`aes` から `ws` に戻ります（医科診療行為の 34 コード）。
- 最も古いマスターは、医薬品・医科診療行為・特定器材が 2012-03、調剤行為が 2012-04 のものです。医科診療行為は、最も古いマスターに価格のない行があるため、3,635 コードは価格のある最初の記録（2014-01 に公開）の反映の前日、つまり 2014-02-01 まで `bdm` です。歯科診療行為は全件のファイルが 2013-09-17 からのため、2012 年の改定で変わらなかったコードは 2013-10-01 まで `bdm` です。

Each daily value has one of the following tags.

| Tag | Meaning | Value |
|---|---|---|
| `bdm` (before digital master) | The period before the first record of the code (for codes whose first record is not a new listing). Mostly the period before the oldest master; values before it cannot be known from the masters | Price in the oldest record. For drugs, the old price (items 24 and 25) if it has a value. If the first record has no price (for drugs, also if the old price is 0), the oldest known price |
| `bsl` (before sale) | The period before the code was newly listed | Price in the new-listing record |
| `ws` (within sale) | The period in which the code is in the master | Price in the master |
| `aes` (after end of sale) | The period after the abolition or deletion of the code is applied | Price in the abolition record. If it is 0 or empty, the price of the previous period |

- The masters do not tell whether a code could actually be used in the `bdm`, `bsl` and `aes` periods. The values in these periods are given for convenience. Please distinguish them by tag in your analysis.
- Twelve dispensing codes introduced in 2023-04 (地域支援体制加算, premiums for community support systems) are `bdm` before their introduction, because the files used for processing have no new-listing record for them.
- For codes without a price in any record (4 drug codes), `point` is `null` (`None` in Python).
- Deletion (change category 1) is treated in the same way as abolition (change category 9). For example, medical procedure 113708510 is `aes` from 2026-05-02 because of a deletion published on 2026-04-01.
- `ws` continues until an abolition or deletion is applied. A small number of codes disappeared from kikin's files without such a record and remain `ws`. Codes listed again after abolition return from `aes` to `ws` (34 medical procedure codes).
- The oldest masters are from 2012-03 for drugs, medical procedures and specific materials, and from 2012-04 for dispensing. For medical procedures, some rows in the oldest master have no price, so 3,635 codes are `bdm` until 2014-02-01, the day before the first record with a price (published in 2014-01) is applied. For dental procedures, full files are available from 2013-09-17, so codes not changed in the 2012 revision are `bdm` until 2013-10-01.

## 価格の反映日 / When price changes are applied

- 価格の改定は、マスターが公開された月の翌月 2 日から反映します。基金に照会した際の回答（「マスター配信は翌月 2 日」）に基づく規則です。公開日は、ファイル名の日付とします。
- 変更年月日（施行日）は反映日に使いません。そのため、施行日より前に公開された改定は、施行日より前から反映されます。主な改定の反映日は次のとおりです（一部の行は後の月に公開され、その翌月 2 日から反映されます）。
  - 令和 8 年度改定（薬価 2026-04-01、診療行為・特定器材 2026-06-01 施行）: 2026-03 に公開されたため、2026-04-02 から
  - 令和 6 年度改定（薬価 2024-04-01、診療行為・特定器材 2024-06-01 施行）: 2024-03 に公開されたため、2024-04-02 から
  - 令和元年 10 月の改定（2019-10-01 施行）: 2019-08 に公開されたため、2019-09-02 から
  - 令和 2 年度改定（2020-04-01 施行）: 2020-03 に公開されたため、2020-04-02 から。施行日が月の 1 日で、前の月に公開された改定は、施行日の翌日から反映されます
- 施行日より前に公開された新規のコードも、公開の翌月 2 日から `ws` になります（値はそれまでの `bsl` と同じです）。例: 2026-03 に公開された、2027-06-01 から使える医科診療行為（入院ベースアップ評価料など 274 コード）と歯科診療行為の新規のコードは、2026-04-02 から `ws` です。
- 廃止の行も、公開された月の翌月 2 日から反映します。そのため、廃止年月日（使用できる最終日）より前から `aes` になるコードがあります（例: 2024-05-31 に廃止の医科診療行為 111015970 は、廃止の行が 2024-03 に公開されたため、2024-04-02 から `aes`）。変更年月日が空で、廃止年月日か経過措置年月日がある行だけは、その日付の翌月 2 日から反映します。
- 同じ日に反映される行は、後に公開された行を優先します。後に公開された廃止の行より後に反映される、先に公開された行（経過措置の行など）は使いません。廃止年月日より後に公開された、廃止以外の行（2022-04 の 1 つのファイルにだけ再び載った調剤行為の 53 コード）も使いません。
- 改定の前後に、改定前のページ（`kihonmasta/r04/` など）に、改定前の基準による版が置かれることがあります（旧基準の並行版）。改定前のページに、次の改定のページの最初の公開日以降に公開されたファイルを並行版とし、全件のファイル（`_ALL`）は使わず、ほかのファイルは新規（変更区分 3）の行だけを使います。
- 基準日（2026-11-01）以降に公開されたファイルは使いません。処理から除いたファイル（並行版、様式の違うファイルなど）は、各ノートブックの説明か出力に示しています。医薬品では、ほかに名前の形が違う 9 件（`y_*Pre.csv` 6 件、`y_r06_*.csv` 2 件、`y_r07_*.csv` 1 件）も使っていません。
- 期間表の `pointlab` は、点数識別をコードごとに前の記録から補い、最初の記録より前は最も古い値で補ったものです。

<!-- -->

- A price revision is applied from the 2nd of the month following the month in which the master was published. This rule is based on kikin's reply to an inquiry ("masters are distributed on the 2nd of the following month"). The publication date is the date in the file name.
- The change date (effective date) in the master is not used for this. Therefore, a revision published before its effective date is applied before the effective date. The main dates are as follows (some rows were published in a later month and are applied from the 2nd of the month after that).
  - Reiwa 8 (2026) revision (drug prices effective 2026-04-01; medical procedures and specific materials effective 2026-06-01): published in 2026-03, so applied from 2026-04-02
  - Reiwa 6 (2024) revision (drug prices effective 2024-04-01; medical procedures and specific materials effective 2024-06-01): published in 2024-03, so applied from 2024-04-02
  - October 2019 (Reiwa 1) revision (effective 2019-10-01): published in 2019-08, so applied from 2019-09-02
  - Reiwa 2 (2020) revision (effective 2020-04-01): published in 2020-03, so applied from 2020-04-02. A revision effective on the 1st of a month and published in the previous month is applied from the day after its effective date
- New codes published before their effective date also become `ws` from the 2nd of the month following publication (the value is the same as in the preceding `bsl` period). For example, new medical procedure codes (274 codes, such as the inpatient base-up evaluation fees) and new dental procedure codes, published in 2026-03 and usable from 2027-06-01, are `ws` from 2026-04-02.
- Abolition rows are also applied from the 2nd of the month following publication. Some codes are therefore tagged `aes` before their abolition date (the last day of use). For example, medical procedure 111015970, abolished on 2024-05-31, is `aes` from 2024-04-02 because its abolition row was published in 2024-03. Only rows that have no change date but have an abolition date or a transitional measure date are applied from the 2nd of the month following that date.
- Among rows that are applied from the same day, the row published later takes precedence. Rows published earlier (such as transitional measure rows) that would be applied after an abolition row published later are not used. Rows other than abolition rows that were published after the abolition date of the code are not used either (53 dispensing codes listed again in one file published in 2022-04).
- Around a revision, versions based on the pre-revision standards may be placed on the page of the previous revision (such as `kihonmasta/r04/`) (parallel versions under the old standards). Files published on the previous revision's page on or after the first publication date of the next revision's page are treated as parallel versions: full files (`_ALL`) are not used, and from the other files only new-listing rows (change category 3) are used.
- Files published on or after the base date (2026-11-01) are not used. The files excluded from processing (parallel versions, files in a different format, etc.) are shown in the notes or output of each notebook. For drugs, nine other files with different name patterns (six `y_*Pre.csv`, two `y_r06_*.csv` and one `y_r07_*.csv`) are not used either.
- `pointlab` in the period tables is the point type of each code, filled forward from earlier records and, before the first record, filled with the oldest value.

## appendix の表 / Tables in appendix

| ファイル | 内容 |
|---|---|
| `dfspan_<出力名>_<時刻>` | 期間表（医薬品・医科・特定器材・歯科・調剤）。値が同じ区間ごとに 1 行。`t1` 以上 `t2` 未満の日の価格が `point`、タグが `tag`。`ymd` は区間の起点の日付（公開日、または廃止年月日など）、`c1_change_category` はその記録の変更区分、`pointlab` は点数識別（医薬品にはない）、`ind` はタグの種類（0: `bdm`・`bsl`、1: `ws`、2: `aes`）。`t2` が 2026-11-01 以降の区間は、対象期間の最後まで続く |
| `dfmeta_<出力名>_<時刻>` | メタ表。コードごとに 1 行で、最も新しい記録の属性。`ymd`・`filename` はその記録の日付とファイル、`next_month_day2` はその記録の反映日。変更分だけのファイルで空の項目は、前の記録の値で補っている |
| `dfmeta_{sy,syhb,syikou,zz}_<時刻>` | 傷病名・修飾語のメタ表（[傷病名・修飾語](#傷病名修飾語--disease-names-and-modifiers)） |
| `dfdiff_{sy,syhb,syikou,zz}_<時刻>` | 傷病名・修飾語の、時点の間の変化 |
| `column_map.csv`・`column_map.xlsx` | 列名の対応表（項番・項目名・英語名・列名・旧列名） |

- 同じ表を parquet・csv・xlsx の 3 つの形式で置いています。csv は UTF-8（BOM なし）で、プログラムから読み込むためのものです。Excel で開くときは xlsx を使ってください。csv・xlsx の 1 列目は、処理の途中の行の番号（pandas の index）で、意味はありません。
- 列名は「c＋項番＋英語名」です。項番は、基金の基本マスターの使用説明書の項番です。コードの列は `c3_code` です（傷病名の移行対応は `c2_old_code`）。

| File | Contents |
|---|---|
| `dfspan_<output name>_<time>` | Period table (drugs, medical procedures, specific materials, dental procedures, dispensing). One row per period with the same value. For days from `t1` (inclusive) to `t2` (exclusive), the price is `point` and the tag is `tag`. `ymd` is the date from which the period is calculated (publication date, abolition date, etc.), `c1_change_category` is the change category of that record, `pointlab` is the point type (not for drugs), and `ind` is the kind of tag (0: `bdm` or `bsl`, 1: `ws`, 2: `aes`). A period with `t2` on or after 2026-11-01 continues to the end of the data period |
| `dfmeta_<output name>_<time>` | Meta table. One row per code with the attributes of the latest record. `ymd` and `filename` are the date and file of that record, and `next_month_day2` is the date from which that record is applied. Items left empty in files that contain only changes are filled from earlier records |
| `dfmeta_{sy,syhb,syikou,zz}_<time>` | Meta tables of disease names and modifiers ([Disease names and modifiers](#傷病名修飾語--disease-names-and-modifiers)) |
| `dfdiff_{sy,syhb,syikou,zz}_<time>` | Changes of disease names and modifiers between snapshots |
| `column_map.csv`, `column_map.xlsx` | Mapping of column names (item number, item name, English name, column name, old column name) |

- Each table is provided in three formats: parquet, csv and xlsx. The csv files are UTF-8 (without BOM) and are meant to be read by programs. Please use the xlsx files when opening the tables in Excel. The first column of the csv and xlsx files is a row number from processing (the pandas index) and has no meaning.
- Column names are "c + item number + English name". The item numbers are those in the manual of the basic masters published by kikin. The code column is `c3_code` (`c2_old_code` for the disease name transitions).

### 項番対応表 / Column names and item numbers

`appendix/column_map.csv` と同じ内容です（出力に現れる列だけ）。旧列名は 2025-08 版までの列名です。

Same content as `appendix/column_map.csv` (only the columns that appear in the outputs). Old names are the column names up to the 2025-08 release. Item names are the Japanese names in the specification.

<details>
<summary>医薬品 / Drugs（iy、10 列 / columns）</summary>

| 項番 / No. | 項目名 / Item | 列名 / Column | 旧列名 / Old | 備考 / Note |
|---|---|---|---|---|
| 1 | 変更区分 | `c1_change_category` | `c0` |  |
| 3 | 医薬品コード | `c3_code` | `c2` |  |
| 5 | 漢字名称 | `c5_name` | `c4` | 医薬品名・規格名 / drug name and strength |
| 10 | 単位 漢字名称 | `c10_unit_name` | `c9` |  |
| 11 | 金額種別 | `c11_amount_type` | `c10` | 新又は現金額の種別 / type of the new or current amount |
| 14 | 麻薬・毒薬・覚醒剤原料・向精神薬 | `c14_narcotic_category` | `c13` |  |
| 15 | 神経破壊剤 | `c15_neurolytic` | `c14` |  |
| 16 | 生物学的製剤 | `c16_biological` | `c15` |  |
| 17 | 後発品 | `c17_generic` | `c16` |  |
| 32 | 薬価基準収載医薬品コード | `c32_nhi_price_code` | `c31` |  |

</details>

<details>
<summary>医科診療行為 / Medical procedures（si、16 列 / columns）</summary>

| 項番 / No. | 項目名 / Item | 列名 / Column | 旧列名 / Old | 備考 / Note |
|---|---|---|---|---|
| 1 | 変更区分 | `c1_change_category` | `c0` |  |
| 3 | 診療行為コード | `c3_code` | `c2` |  |
| 5 | 省略漢字名称 | `c5_abbr_name` | `c4` |  |
| 10 | 単位 漢字名称 | `c10_unit_name` | `c9` |  |
| 11 | 点数識別 | `c11_point_type` | `c10` | 新又は現点数の種別 / type of the new or current points |
| 14 | 後期高齢者医療適用区分 | `c14_late_elderly_category` | `c13` |  |
| 15 | 点数欄集計先識別（入院外） | `c15_outpatient_tally_code` | `c14` |  |
| 16 | 包括対象検査 | `c16_bundled_test` | `c15` |  |
| 17 | 予備 | `c17_reserved` | `c16` |  |
| 32 | 上限値 | `c32_upper_limit` | `c31` | 数量データの上限値 / upper limit of quantity data |
| 90 | コード表用番号 章 | `c90_code_chapter` | `c89` | 日ごとの JSON の ctn_1 / ctn_1 in the daily JSON |
| 91 | コード表用番号 部 | `c91_code_part` | `c90` | 日ごとの JSON の ctn_2 / ctn_2 in the daily JSON |
| 92 | コード表用番号 区分番号 | `c92_code_section` | `c91` | 日ごとの JSON の ctn_3 / ctn_3 in the daily JSON |
| 93 | コード表用番号 枝番 | `c93_code_branch` | `c92` | 日ごとの JSON の ctn_4 / ctn_4 in the daily JSON |
| 94 | コード表用番号 項番 | `c94_code_item` | `c93` | 日ごとの JSON の ctn_5 / ctn_5 in the daily JSON |
| 95 | 告示・通知関連番号 章 | `c95_ref_chapter` | `c94` |  |

</details>

<details>
<summary>特定器材 / Specific materials（to、19 列 / columns）</summary>

| 項番 / No. | 項目名 / Item | 列名 / Column | 旧列名 / Old | 備考 / Note |
|---|---|---|---|---|
| 1 | 変更区分 | `c1_change_category` | `c0` |  |
| 3 | 特定器材コード | `c3_code` | `c2` |  |
| 5 | 漢字名称 | `c5_name` | `c4` | 特定器材名・規格名 / material name and specification |
| 8 | 単位 コード | `c8_unit_code` | `c7` |  |
| 9 | 単位 漢字有効桁数 | `c9_unit_name_length` | `c8` |  |
| 10 | 単位 漢字名称 | `c10_unit_name` | `c9` |  |
| 11 | 金額種別 | `c11_amount_type` | `c10` | 新又は現金額の種別 / type of the new or current amount |
| 12 | 新又は現金額 | `c12_amount` | `c11` |  |
| 14 | 年齢加算区分 | `c14_age_addition_category` | `c13` |  |
| 15 | 下限年齢 | `c15_min_age` | `c14` |  |
| 16 | 上限年齢 | `c16_max_age` | `c15` | 算定可能な年齢の上限値＋1 / upper age limit for calculation + 1 |
| 17 | 予備（古い様式では旧金額種別） | `c17_old_amount_type` | `c16` | 2026-11 版の様式集では予備 / reserved in the 2026-11 specification |
| 18 | 予備（古い様式では旧金額） | `c18_old_amount` | `c17` | 2026-11 版の様式集では予備 / reserved in the 2026-11 specification |
| 21 | 酸素等区分 | `c21_oxygen_category` | `c20` | 日ごとの JSON のキー / key in the daily JSON |
| 22 | 特定器材種別 | `c22_material_type` | `c21` | 日ごとの JSON のキー / key in the daily JSON |
| 23 | 上限価格 | `c23_price_cap` | `c22` | 日ごとの JSON のキー / key in the daily JSON |
| 30 | 廃止年月日 | `c30_abolished_date` | `c29` | 日ごとの JSON のキー / key in the daily JSON |
| 33 | ＤＰＣ適用区分 | `c33_dpc_category` | `c32` | 日ごとの JSON のキー / key in the daily JSON |
| 37 | 基本漢字名称 | `c37_basic_name` | `c36` |  |

</details>

<details>
<summary>歯科診療行為 / Dental procedures（ss、12 列 / columns）</summary>

| 項番 / No. | 項目名 / Item | 列名 / Column | 備考 / Note |
|---|---|---|---|
| 1 | 変更区分 | `c1_change_category` |  |
| 3 | 歯科診療行為コード | `c3_code` |  |
| 4 | 告示番号 区分 | `c4_notice_category` | 日ごとの JSON のキー / key in the daily JSON |
| 5 | 告示番号 区分番号 | `c5_notice_number` | 日ごとの JSON のキー / key in the daily JSON |
| 6 | 告示番号 枝番 | `c6_notice_branch` | 日ごとの JSON のキー / key in the daily JSON |
| 7 | 告示番号 項番 | `c7_notice_item` | 日ごとの JSON のキー / key in the daily JSON |
| 8 | 加算コード | `c8_addition_code` |  |
| 9 | 診療行為名称 基本名称 | `c9_basic_name` | 日ごとの JSON のキー / key in the daily JSON |
| 10 | 診療行為名称 省略名称 | `c10_abbr_name` | 日ごとの JSON の name / name in the daily JSON |
| 11 | 点数等識別 | `c11_point_type` | 新又は現点数の種別。日ごとの JSON の pointlabel / type of the new or current points; pointlabel in the daily JSON |
| 15 | 入外適用区分 | `c15_inout_category` |  |
| 16 | 後期高齢者医療適用区分 | `c16_late_elderly_category` |  |

</details>

<details>
<summary>調剤行為 / Dispensing（cz、14 列 / columns）</summary>

| 項番 / No. | 項目名 / Item | 列名 / Column | 備考 / Note |
|---|---|---|---|
| 1 | 変更区分 | `c1_change_category` |  |
| 3 | 調剤行為コード | `c3_code` |  |
| 5 | 調剤行為名称 漢字名称 | `c5_name` | 日ごとの JSON の name / name in the daily JSON |
| 10 | 新又は現点数点数識別 | `c10_point_type` | 日ごとの JSON の pointlabel / pointlabel in the daily JSON |
| 11 | 調剤数量計算フラグ | `c11_quantity_calc_flag` | 日ごとの JSON のキー / key in the daily JSON |
| 13 | 点数計算 きざみ値計算識別 | `c13_step_calc_flag` | 日ごとの JSON のキー / key in the daily JSON |
| 14 | 点数計算 下限値 | `c14_step_lower_limit` |  |
| 15 | 点数計算 上限値 | `c15_step_upper_limit` |  |
| 16 | 点数計算 きざみ値 | `c16_step_size` |  |
| 17 | 点数計算 きざみ点数 | `c17_step_points` | 項番 12 と同じく 100 で割って点数にした値 / divided by 100 to give points, as for item 12 |
| 28 | 調剤行為種類（１） | `c28_act_type_1` |  |
| 29 | 調剤行為種類（２） | `c29_act_type_2` |  |
| 30 | 後期高齢者適用区分 | `c30_late_elderly_category` |  |
| 63 | コード表用番号 | `c63_code_table_number` | 日ごとの JSON のキー / key in the daily JSON |

</details>

<details>
<summary>傷病名 / Disease names（sy、39 列 / columns）</summary>

| 項番 / No. | 項目名 / Item | 列名 / Column | 備考 / Note |
|---|---|---|---|
| 1 | 変更区分 | `c1_change_category` |  |
| 2 | マスター種別 | `c2_master_type` |  |
| 3 | 傷病名コード | `c3_code` |  |
| 4 | 移行先コード | `c4_successor_code` |  |
| 5 | 傷病名基本名称桁数 | `c5_basic_name_length` |  |
| 6 | 傷病名基本名称 | `c6_basic_name` |  |
| 7 | 傷病名省略名称桁数 | `c7_abbr_name_length` |  |
| 8 | 傷病名省略名称 | `c8_abbr_name` |  |
| 9 | 傷病名カナ名称桁数 | `c9_kana_name_length` |  |
| 10 | 傷病名カナ名称 | `c10_kana_name` |  |
| 11 | 病名管理番号 | `c11_management_no` |  |
| 12 | 採択区分 | `c12_adoption_category` |  |
| 13 | 病名交換用コード | `c13_exchange_code` |  |
| 16 | ＩＣＤ－１０－１（２０１３） | `c16_icd10_1` | 基礎疾患の ICD-10 / ICD-10 of the underlying disease |
| 17 | ＩＣＤ－１０－２（２０１３） | `c17_icd10_2` | 症状発現の ICD-10 / ICD-10 of the manifestation |
| 19 | 単独使用禁止区分 | `c19_standalone_prohibited` |  |
| 20 | 保険請求外区分 | `c20_non_claimable` |  |
| 21 | 特定疾患等対象区分 | `c21_specified_disease_category` |  |
| 22 | 収載年月日 | `c22_listed_date` |  |
| 23 | 変更年月日 | `c23_changed_date` |  |
| 24 | 廃止年月日 | `c24_abolished_date` |  |
| 25 | 傷病名基本名称（変更情報） | `c25_basic_name_changed` |  |
| 26 | 傷病名省略名称（変更情報） | `c26_abbr_name_changed` |  |
| 27 | 傷病名カナ名称（変更情報） | `c27_kana_name_changed` |  |
| 28 | 採択区分（変更情報） | `c28_adoption_category_changed` |  |
| 29 | 病名交換用コード（変更情報） | `c29_exchange_code_changed` |  |
| 32 | 歯科傷病名省略名称（変更情報） | `c32_dental_abbr_name_changed` |  |
| 33 | 難病外来対象区分（変更情報） | `c33_intractable_outpatient_changed` |  |
| 34 | 歯科特定疾患対象区分（変更情報） | `c34_dental_specified_disease_changed` |  |
| 35 | 単独使用禁止区分（変更情報） | `c35_standalone_prohibited_changed` |  |
| 36 | 保険請求外区分（変更情報） | `c36_non_claimable_changed` |  |
| 37 | 特定疾患等対象区分（変更情報） | `c37_specified_disease_category_changed` |  |
| 38 | 移行先病名管理番号 | `c38_successor_management_no` |  |
| 39 | 歯科傷病名省略名称 | `c39_dental_abbr_name` |  |
| 42 | 歯科傷病名省略名称桁数 | `c42_dental_abbr_name_length` |  |
| 43 | 難病外来対象区分 | `c43_intractable_outpatient_category` |  |
| 44 | 歯科特定疾患対象区分 | `c44_dental_specified_disease_category` |  |
| 45 | ＩＣＤ－１０－１（２０１３）（変更情報） | `c45_icd10_1_changed` |  |
| 46 | ＩＣＤ－１０－２（２０１３）（変更情報） | `c46_icd10_2_changed` |  |

</details>

<details>
<summary>旧傷病名 / Abolished disease names（syhb、39 列 / columns）</summary>

| 項番 / No. | 項目名 / Item | 列名 / Column | 備考 / Note |
|---|---|---|---|
| 1 | 変更区分 | `c1_change_category` |  |
| 2 | マスター種別 | `c2_master_type` |  |
| 3 | 傷病名コード | `c3_code` |  |
| 4 | 移行先コード | `c4_successor_code` |  |
| 5 | 傷病名基本名称桁数 | `c5_basic_name_length` |  |
| 6 | 傷病名基本名称 | `c6_basic_name` |  |
| 7 | 傷病名省略名称桁数 | `c7_abbr_name_length` |  |
| 8 | 傷病名省略名称 | `c8_abbr_name` |  |
| 9 | 傷病名カナ名称桁数 | `c9_kana_name_length` |  |
| 10 | 傷病名カナ名称 | `c10_kana_name` |  |
| 11 | 病名管理番号 | `c11_management_no` |  |
| 12 | 採択区分 | `c12_adoption_category` |  |
| 13 | 病名交換用コード | `c13_exchange_code` |  |
| 16 | ＩＣＤ－１０－１（２０１３） | `c16_icd10_1` | 基礎疾患の ICD-10 / ICD-10 of the underlying disease |
| 17 | ＩＣＤ－１０－２（２０１３） | `c17_icd10_2` | 症状発現の ICD-10 / ICD-10 of the manifestation |
| 19 | 単独使用禁止区分 | `c19_standalone_prohibited` |  |
| 20 | 保険請求外区分 | `c20_non_claimable` |  |
| 21 | 特定疾患等対象区分 | `c21_specified_disease_category` |  |
| 22 | 収載年月日 | `c22_listed_date` |  |
| 23 | 変更年月日 | `c23_changed_date` |  |
| 24 | 廃止年月日 | `c24_abolished_date` |  |
| 25 | 傷病名基本名称（変更情報） | `c25_basic_name_changed` |  |
| 26 | 傷病名省略名称（変更情報） | `c26_abbr_name_changed` |  |
| 27 | 傷病名カナ名称（変更情報） | `c27_kana_name_changed` |  |
| 28 | 採択区分（変更情報） | `c28_adoption_category_changed` |  |
| 29 | 病名交換用コード（変更情報） | `c29_exchange_code_changed` |  |
| 32 | 歯科傷病名省略名称（変更情報） | `c32_dental_abbr_name_changed` |  |
| 33 | 難病外来対象区分（変更情報） | `c33_intractable_outpatient_changed` |  |
| 34 | 歯科特定疾患対象区分（変更情報） | `c34_dental_specified_disease_changed` |  |
| 35 | 単独使用禁止区分（変更情報） | `c35_standalone_prohibited_changed` |  |
| 36 | 保険請求外区分（変更情報） | `c36_non_claimable_changed` |  |
| 37 | 特定疾患等対象区分（変更情報） | `c37_specified_disease_category_changed` |  |
| 38 | 移行先病名管理番号 | `c38_successor_management_no` |  |
| 39 | 歯科傷病名省略名称 | `c39_dental_abbr_name` |  |
| 42 | 歯科傷病名省略名称桁数 | `c42_dental_abbr_name_length` |  |
| 43 | 難病外来対象区分 | `c43_intractable_outpatient_category` |  |
| 44 | 歯科特定疾患対象区分 | `c44_dental_specified_disease_category` |  |
| 45 | ＩＣＤ－１０－１（２０１３）（変更情報） | `c45_icd10_1_changed` |  |
| 46 | ＩＣＤ－１０－２（２０１３）（変更情報） | `c46_icd10_2_changed` |  |

</details>

<details>
<summary>傷病名の移行対応 / Disease name transitions（syikou、7 列 / columns）</summary>

| 項番 / No. | 項目名 / Item | 列名 / Column | 備考 / Note |
|---|---|---|---|
| 1 | 移行区分 | `c1_transition_category` | 2: 同義語、3: 類義語、4: その他の参考病名、5: 廃止病名 / 2: synonym, 3: similar term, 4: other reference name, 5: abolished name |
| 2 | 旧傷病名コード | `c2_old_code` |  |
| 3 | 傷病名 | `c3_old_name` | 旧傷病名管理ファイルの傷病名基本名称 / basic disease name in the abolished disease name file |
| 4 | 変更区分 | `c4_change_category` |  |
| 5 | 移行先コード | `c5_successor_code` |  |
| 6 | 参考コード | `c6_reference_code` |  |
| 7 | 参考傷病名 | `c7_reference_name` |  |

</details>

<details>
<summary>修飾語 / Modifiers（zz、15 列 / columns）</summary>

| 項番 / No. | 項目名 / Item | 列名 / Column | 備考 / Note |
|---|---|---|---|
| 1 | 変更区分 | `c1_change_category` |  |
| 2 | マスター種別 | `c2_master_type` |  |
| 3 | 修飾語コード | `c3_code` |  |
| 6 | 修飾語名称桁数 | `c6_name_length` |  |
| 7 | 修飾語名称 | `c7_name` |  |
| 9 | 修飾語カナ名称桁数 | `c9_kana_name_length` |  |
| 10 | 修飾語カナ名称 | `c10_kana_name` |  |
| 12 | 修飾語名称（変更情報） | `c12_name_changed` |  |
| 13 | 修飾語カナ名称（変更情報） | `c13_kana_name_changed` |  |
| 14 | 収載年月日 | `c14_listed_date` |  |
| 15 | 変更年月日 | `c15_changed_date` |  |
| 16 | 廃止年月日 | `c16_abolished_date` |  |
| 17 | 修飾語管理番号 | `c17_management_no` |  |
| 18 | 修飾語交換用コード | `c18_exchange_code` |  |
| 19 | 修飾語区分 | `c19_modifier_category` |  |

</details>

## 傷病名・修飾語 / Disease names and modifiers

- 元データは、基金のサイトにある全件の版（2024-01-01・2026-01-01・2026-06-01 の 3 時点）だけです。過去の版は入手できないため、それより前の変化は追えません。価格がないため、日ごとの JSON は作っていません。
- `dfmeta_*` はコードごとに 1 行で、最も新しい時点の内容と、`snapshot_first`（最初に載った時点）、`snapshot_last`（最後に載った時点）、`snapshots`（載っている時点。`;` 区切り）、`in_latest`（最も新しい時点に載っているか）です。
- `dfdiff_*` は、隣り合う時点の間の変化です。`diff` は `added`（追加されたコード）、`removed`（なくなったコード）、`changed`（値が変わった項目。`item` が列名、`value_from`・`value_to` が前後の値）です。変更区分・桁数・変更情報の項目は比べていません。
- 傷病名（`sy`）からなくなったコード（`in_latest` が False）の廃止年月日（`c24_abolished_date`）は、`99999999` のままです。実際の廃止年月日は、旧傷病名（`syhb`）にあります。`syhb` には、廃止年月日がまだ来ていない（まだ使える）コードもあります。
- 旧傷病名（`syhb`）では、廃止年月日を過ぎたコードの ICD-10 などの項目が、後の時点で空になります。`dfmeta_syhb` は最も新しい時点の値をそのまま載せているため、空のままです。以前の値を `dfdiff_syhb` の `value_from` か `dfmeta_sy`（傷病名に載っていたときの行）で見られるのは、ICD-10 が空の 7,980 コードのうち 198 コードだけです。ほかのコードは、傷病名の移行対応（`syikou`）に移行先のコードがあれば、その傷病名で確かめてください。
- 傷病名の移行対応（`syikou`）は、旧傷病名コード（`c2_old_code`）から移行先コード（`c5_successor_code`）への対応表です。

<!-- -->

- The source data are only the full versions on kikin's website (three snapshots: 2024-01-01, 2026-01-01 and 2026-06-01). Earlier versions are not available, so changes before them cannot be traced. As these masters have no prices, no daily JSON files are made.
- `dfmeta_*` has one row per code with the content of the latest snapshot, `snapshot_first` (first snapshot that lists the code), `snapshot_last` (last snapshot that lists the code), `snapshots` (snapshots that list the code, separated by `;`) and `in_latest` (whether the latest snapshot lists the code).
- `dfdiff_*` lists the changes between adjacent snapshots. `diff` is `added` (code added), `removed` (code removed) or `changed` (value of an item changed; `item` is the column name, and `value_from` and `value_to` are the values before and after). Change categories, lengths and change-information items are not compared.
- For codes removed from the disease names (`sy`) (`in_latest` is False), the abolition date (`c24_abolished_date`) remains `99999999`. The actual abolition date is in the abolished disease names (`syhb`). `syhb` also contains codes whose abolition date has not yet come (codes that can still be used).
- In the abolished disease names (`syhb`), items such as ICD-10 become empty in later snapshots for codes past their abolition date. `dfmeta_syhb` keeps the values of the latest snapshot as they are, so these items are empty there. Earlier values can be found in `value_from` of `dfdiff_syhb` or in `dfmeta_sy` (the rows from when the codes were in the disease names) for only 198 of the 7,980 codes with empty ICD-10. For the others, please check the successor code in the disease name transitions (`syikou`), if there is one.
- The disease name transitions (`syikou`) map abolished disease name codes (`c2_old_code`) to successor codes (`c5_successor_code`).

## 処理の流れ / Processing

ノートブックは `note/` で実行します。元データは、`note/` から見て `../../dat/kikin/`（リポジトリのフォルダと同じ階層の `dat/kikin/`）に置きます。  
Step.1 と Step.2 の後、Step.3〜5・8〜11 はそれぞれ単独で実行できます。Step.6・7 は、日ごとの JSON（Step.3 の出力、または Releases の zip）を読む例です。

Run the notebooks in `note/`. Place the source data in `../../dat/kikin/` as seen from `note/` (that is, `dat/kikin/` at the same level as the repository folder).  
After Step.1 and Step.2, Step.3–5 and Step.8–11 can each be run on their own. Step.6 and Step.7 are examples that read the daily JSON files (the output of Step.3 or the zip file from Releases).

### Step.1
基金の点数表のページから、リンクを再帰的にたどってダウンロードします（`step1_dl_from_kikin`。2026-12 で約 2 分、約 570MB）。保存先を変えるときは、ノートブックのパスを書き換えてください。

Recursive download from kikin's fee table pages (`step1_dl_from_kikin`; about 2 minutes and about 570MB in 2026-12). To change the destination, edit the paths in the notebook.

wget のオプションの詳細 / Details of the wget options:  
https://4thsight.xyz/427  

```
wget -rkp -np -linf -P ../../dat/kikin/ https://www.hpdx.or.jp/seikyushiharai/tensuhyo/index.html > ../log.txt 2>&1 
echo $?":exit status" >> ../log.txt
```

### Step.2
zip を展開し、ファイルの一覧（`note/masterfile_*`）と日付表（`note/datefile_*`）を作ります（`step2_create_list_of_files`）。ファイル名から接頭辞と公開日を読み、SHA-256 などを付けます。対象期間は、先頭の変数 `dt_base_str`（基準日。この日の前日まで）で決まります。

Creation of a list of files and metadata (`step2_create_list_of_files`).  
The downloaded zip files are unzipped, and the file list (`note/masterfile_*`) and the date table (`note/datefile_*`) are created. The prefix and the publication date are read from each file name, and SHA-256 and other metadata are added. The data period is set by the variable `dt_base_str` at the top (the base date; the period ends on the day before it).

### Step.3
医薬品（IY）のマスターを作ります（`step3_iy`）。医薬品コードと日付から、タグ付きの薬価（円）を引けるようにします。タグの意味は[タグと値の付け方](#タグと値の付け方--tags-and-values)を参照してください。

IY master creation (`step3_iy`).

drug code -> date (string, such as "2023-04-05") -> drug price (yen) with a tag.  
master requirement:

This master gives the price (yakka) of a drug on a given day.
1. When the drug code appears in the time before first digital iy master, this should return the old value defined in the master with the "bdm", before digital master tag.
1. When the drug code appears in past from drug being available, this should return the first value defined in the future with the "bsl", before sale tag.
1. When the drug code appears in sale, this should return the value define in master, with the "ws", within sale tag.
1. When the drug code appears in the future from the drug being unavailable, this should return the last value defined the past with "aes", after end of sale tag.

This master should give you several additional info  
"nplcode": NHI Price Listed Drug Code, 薬価基準収載医薬品コード  
"cat_for_mental", "cat_neuro_break", "cat_bio", "cat_generic": categories in the master  

Details in the manual of the basic masters (e.g. master_1_20261112.pdf) from kikin's website.

### Step.4
医科診療行為（SI）のマスターを作ります（`step4_si`）。価格は主に点数で、円ではありません。点数識別（`pointlabel`）を確かめてから使ってください。

SI master creation (`step4_si`).

The price of si code is mainly described by point, not yen.  
So the master created has the point type (pointlabel).  
Users have to check the point type to use the price.

### Step.5
特定器材（TO）のマスターを作ります（`step5_to`）。価格は主に円です。金額種別（`pointlabel`）を確かめてから使ってください。

TO master creation (`step5_to`).

The price of to code is mainly described by yen.  
But the master created has the amount type (pointlabel).  
Users have to check the amount type to use the price.

### Step.6
日ごとの JSON を、値が変わる日だけを残した辞書にして、日付から値を引く例です（`step6_rangedict`、Python）。全マスターを日ごとのまま読むと大きなメモリが要るためです。実行の前に、Releases の `output_iy.zip` を展開してください。

Custom dictionary with range info (`step6_rangedict`).

Reading whole masters requires you large memory.  
It may be good to have range info in master to compress master size.  
One example of usage is written. Unzip `output_iy.zip` from Releases before running.

### Step.7
Step.6 と同じ例の Julia 版です（`step7_rangedict_julia`）。

Custom dictionary with range info (`step7_rangedict_julia`).

Ver Julia.

### Step.8
歯科診療行為（SS）のマスターを作ります（`step8_ss`）。作り方は Step.4 と同じです。

SS (dental procedures) master creation (`step8_ss`), in the same way as Step.4.

### Step.9
調剤行為（CZ）のマスターを作ります（`step9_cz`）。作り方は Step.4 と同じで、点数は 100 で割っています。

CZ (dispensing) master creation (`step9_cz`), in the same way as Step.4. The points are divided by 100.

### Step.10
傷病名・旧傷病名・移行対応の表を作ります（`step10_sy`）。

SY tables (`step10_sy`): disease names, abolished disease names and disease name transitions.

### Step.11
修飾語の表を作ります（`step11_zz`）。

ZZ tables (`step11_zz`): modifiers.

### 出力 / output memo

Step.3〜5・8・9 は `output_*/` に日ごとの JSON を、Step.3〜5・8〜11 は `appendix/` に表を書き出します。  
新しい版を作るときは、Step.2 の `dt_base_str` を変えて実行し、Step.3 以降の先頭の変数（`f_pq`・`fdt_pq`）を新しい一覧の名前に書き換えます。ノートブックは古い出力を消さないので、`output_*/` を空にしてから実行してください。clone した直後のように `output_iy/`・`output_si/`・`output_to/` がないときは、Step.3〜5 の前に作ってください。

Step.3–5, 8 and 9 write the daily JSON files to `output_*/`, and Step.3–5 and 8–11 write the tables to `appendix/`.  
To create a new release, change `dt_base_str` in Step.2 and run it, and then rewrite the variables at the top of Step.3 and later (`f_pq`, `fdt_pq`) to the names of the new list. The notebooks do not delete old outputs, so please empty `output_*/` before running them. If `output_iy/`, `output_si/` and `output_to/` do not exist, as in a fresh clone, please create them before Step.3–5.

## 実行環境 / Environment

- Python 3.10。使ったパッケージの版は `requirements.txt` にあります（`pip install -r requirements.txt`）。2026-12 版は Python 3.10.22、pandas 2.2.2、numpy 1.26.4、pyarrow 11.0.0 で作りました。pandas 3 では確かめていません。
- wget（Step.1）
- Julia（Step.7 だけ。1.10 で確かめました）と、パッケージ JSON・DataFrames・DataFramesMeta・ShiftedArrays・OrderedCollections
- 処理時間の目安（24 コア）: Step.3 約 13 分、Step.4 約 3 分、ほかは 1 分前後
- `mambalist.txt` は 2025-08 版の環境（Ubuntu 22.04 LTS、WSL2）の記録です。

<!-- -->

- Python 3.10. The versions of the packages used are in `requirements.txt` (`pip install -r requirements.txt`). The 2026-12 release was created with Python 3.10.22, pandas 2.2.2, numpy 1.26.4 and pyarrow 11.0.0. pandas 3 has not been tested.
- wget (Step.1)
- Julia (Step.7 only; tested with 1.10) and the packages JSON, DataFrames, DataFramesMeta, ShiftedArrays and OrderedCollections
- Approximate processing time (24 cores): Step.3 about 13 minutes, Step.4 about 3 minutes, the others about 1 minute
- `mambalist.txt` is the record of the environment for the 2025-08 release (Ubuntu 22.04 LTS, WSL2).

## usage

```bash
git clone https://github.com/fk506cni/ndb_master_creation
```

## Caution.

### License about our codes: GPLv3

我々のコードのライセンスはGPLv3としています。  

ただし、オリジナルのマスターファイルは基金の管理下にあり、本プロジェクトのライセンスの範疇にはありません。  
本研究でオリジナルのマスターを二次利用して作成したファイル群（Releases で配布する output_iy, output_si, output_to, output_ss, output_cz の zip と、appendix 内の表）については自己責任の元、非営利目的に限りご自由に利用いただけますが、商用利用および再配布は禁止いたします。  

処理内容の修正等が必要であればissueに投稿ください。  
あるいは改めて基金HPよりダウンロードし、ご自身で処理を実行してください。  

Our code is licensed under GPLv3.

However, the original master files are under the control of kikin (医療情報基盤・診療報酬審査支払機構, formerly 社会保険診療報酬支払基金) and are not covered by the license for this project.
You can freely use the output files created by secondary use of the original master (the zip files of output_iy, output_si, output_to, output_ss and output_cz distributed in Releases, and the tables in appendix) for non-commercial purposes at your own risk, but commercial use and redistribution are prohibited.
If you need to modify the processing content, please post an issue, or download the masters again from kikin's website and execute the processing yourself.
