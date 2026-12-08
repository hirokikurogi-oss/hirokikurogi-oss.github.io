# スクリーンショット配置場所

`index.html`、`works/hondana/index.md`、`works/taikyo-note/index.md`、`works/iryohi-memo/index.md`、`works/plain-bp/index.md`、`works/uriagecho/index.md` が参照するファイル。

## 本棚（hondana）

App Store に登録した画像（`~/Documents/Claude/hondana-screenshots/upload_1206x2622/`、架空の書名と自作の表紙）を 828×1800 に縮小したもの（2026-10-27 に差し替え）。1.0.5 で画面が変わったシリーズ詳細だけ、2026-12-04 に 1.0.5 の素の画面へ差し替えた。統計の画面（1.0.5 の `06_stats.png`）は事例ページの表が3列のため載せていない。

| ファイル名 | 内容 | 元のファイル |
|---|---|---|
| `01_shelf.png` | 本棚（表紙グリッド） | `01_shelf.png` |
| `03_series.png` | シリーズ詳細（抜け巻の表示と巻の帯） | `~/Documents/Claude/hondana-screenshots/raw_1.0.5/iphone/03_series_detail.png`（1.0.5 の素の画面、1206×2622 を縮小。公開中の 1.0.5 のストア3枚目と同じ画面。2026-12-04 更新） |
| `04_detail.png` | 書籍詳細 | `04_book_detail.png` |

## 退去ノート

App Store に登録した画像（`~/Documents/Claude/taikyo_note/docs/screenshots/ja/`）を 414×900 に縮小したもの。

| ファイル名 | 内容 | 元のファイル |
|---|---|---|
| `taikyo_01_rooms.png` | 部屋一覧（撮影の進み具合） | `iphone_04_rooms.png` |
| `taikyo_02_compare.png` | 入居時と退去時の比較 | `iphone_03_compare.png` |
| `taikyo_03_pdf.png` | PDF の書き出し設定（`works/taikyo-note` のみ） | `iphone_07_pdf.png` |

## 医療費と交通費のメモ

`~/Documents/Claude/iryohi_memo/docs/screenshots/raw/`（見出しなしの素の画面、1206×2622）を 414×900 に縮小したもの。架空の家族・支払先のデータ。

| ファイル名 | 内容 | 元のファイル |
|---|---|---|
| `iryohi_01_home.png` | 年の合計と月ごとの支払（月ごとの棒グラフ、人別・区分別の内訳、所得と「10万円または所得の5％」の目安つき） | `03_home.png`（ブランチ `feat/v1.3-home-graph`、2026-12-02 撮影のグラフ入りホーム。公開中の 1.3.0 のストア3枚目と同じ画面。2026-12-04 更新） |
| `iryohi_02_edit.png` | 病院代と交通費の入力 | 2026-11-14 に撮り直し（`iryohi_memo/tool/demo/demo_main.dart` のデモデータ、iPhone 17 Pro のシミュレータ、1206×2622 を縮小）。ストア用の `01_edit.png` は上部が切れているため使わない |
| `iryohi_03_export.png` | 集計フォームへの書き出し | `02_export.png` |

## 家庭血圧ノート（Plain BP）

`~/Documents/Claude/plain_bp/docs/screenshots/raw/ja/`（見出しなしの素の画面）を縮小したもの。架空のデータ。公開版 1.0 の画面（2026-12-07 追加）。

| ファイル名 | 内容 | 元のファイル |
|---|---|---|
| `bp_01_home.png` | 朝・夜の平均とグラフ（414×900） | `03_family.png`（PDF と同じ人・期間） |
| `bp_02_pdf.png` | 医師に見せる PDF の1ページ目（紙の比率のまま 414×586） | `02_pdf.png` |
| `bp_03_entry.png` | 記録の追加（414×900、`works/plain-bp` のみ） | `04_entry.png` |

## アプリ売上帳

`~/Documents/Claude/uriagecho/docs/screenshots/raw/`（見出しなしの素の画面、ストア画像と同じ撮影）を 414×900 に縮小したもの。架空のアプリと金額のサンプルデータ。公開版 1.0 の画面（2026-12-09 追加）。

| ファイル名 | 内容 | 元のファイル |
|---|---|---|
| `uriage_01_home.png` | 年間の受取額と月別の棒グラフ | `01_home.png` |
| `uriage_02_month.png` | 入金を入れると海外分が出る月の詳細 | `02_month.png` |
| `uriage_03_settings.png` | 勘定科目・税区分・発生日の決め方の設定（`works/uriagecho` のみ） | `04_settings.png` |

## 配置ルール

- 縮小は `sips -z <高さ> <幅> <元> --out <先>` で行う（アスペクト比は 1206:2622 / 1320:2868 でほぼ同じ）
- 蔵書や物件が登録された状態で撮影する（空の画面では機能が伝わらない）
