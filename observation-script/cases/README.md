# 観測指示書のテストケース

nobs 2.230904_public に入力の表を与えて作った観測指示書です。観測指示書の作成ソフトを作り直すとき、同じ入力から同じ出力が出るかを突き合わせるのに使います。

- 入力の表の仕様は [observation-table v1](../../observation-table/v1.md)、出力の仕様は [observation-script v1](../v1.md) です。
- テストケースを公開リポジトリに置くことは、所長が了承しました（nro-user-tools の聞き取り 2026-12-14）。

## 作り方

- nobs を、ネットワークのない隔離した環境で、文字の画面のモード（`--cui`）で動かして作りました。
- nobs の生成の処理は変えていません。変えたのは次の点だけです。
  - 作ったファイルを COSMOS に渡す処理を止めた。
  - 生成の日時を `2000-01-01 00:00:00.000000` に固定した（`# GENERATED_TIME_AND_DATE=` の行）。
- 同じ入力から2回作り、出力がバイト単位で同じになることを確かめました。
- 入力は、次のどちらかです。
  - 装置の表（`.ndevice`、`.cdevice`）は、nobs に付いてきた見本をそのまま使った。ただし `onon-forest-test` と `otf-forest-osjo` は、見本の静止周波数を書き換えたもの。
  - それ以外の表は、nobs のキーの定義から組み立てた合成の表。観測者とグループは `nobs`、プロジェクトは `proj5`、`proj6` という合成の名前です。

## 公開のために変えたところ

- **`SEND MLPPS` の引数：** 本物の出力には、望遠鏡の側の計算機のパスが入ります。ここでは `'<LO_SWITCH>'` に置き換えています。突き合わせるときは、この行の引数を比べないでください。
- **エラーのケース：** 実行の記録から、`Error` で始まる行だけを `expected/error.txt` に残しました。

## 並び

各ケースは `input/`（入力の表）と `expected/`（nobs の出力）からなります。起点の表は、`input/` の `.nobserve`（線）か `.cobserve`（連続波）です。

### nobs が出力を作るケース（22）

| ケース | 観測モード | 受信機 | 補足 |
|---|---|---|---|
| `psw-h40` | SP（PSW） | H40 | |
| `psw-forest-sfjo` | SP（PSW） | FOREST | 2017 年の出力（NOBS 1.1710）のヘッダから入力を組み直した。`.start`、`.tune`、`.dat` は、版と生成の日時の行を除いて 2017 年の出力と一致した |
| `psw-forest-1beam` | SP（PSW） | FOREST 1 ビーム | |
| `onon-forest-nfjo` | O2（ON-ON） | FOREST 2 ビーム | 2017 年の出力のヘッダから組み直した。`.dat` とヘッダは一致。`.start`、`.tune` の違いは、ON-ON での RXR の扱いが版で変わったことで説明できる |
| `onon-forest-test` | O2（ON-ON） | FOREST 2 ビーム | 2017 年の出力に近づけた入力。完全には再現していない |
| `otf-forest-fcal` | OTF | FOREST | 見本の `f_cal.nscan` の古いキー `T_DUMP_OTF` を `DUMP_TIME_OTF` に直したもの |
| `otf-forest-osjo` | OTF | FOREST | 2017 年の出力に近づけた入力。完全には再現していない |
| `otf-t70` | OTF | T70 | |
| `cp-z45` | CP（5 点） | Z45 | |
| `ra-h22h40` | RA | H22、H40 | OFF 点を絶対座標で与える |
| `gm-t70-lb` | GM（3×3） | T70 | 天体を銀河座標で与える |
| `cont-csc-h40` | CSC（連続波） | H40 | `continfo` も出る |
| `psw-h40-2off` | SP（PSW） | H40 | `psw-h40` の入力を書き換えた。OFF が2種類（`1*2*`）、較正の間隔 2、くり返し 5 |
| `psw-forest-2off` | SP（PSW） | FOREST 4 ビーム | `psw-forest-sfjo` の入力を書き換えた。OFF が2種類（`1*2*`）、較正の間隔 2、くり返し 5 |
| `psw-forest-1beam-usbh` | SP（PSW） | FOREST 1 ビーム | `psw-forest-1beam` の入力を書き換えた。IF が `USB-H`、ビームの回転角 90°、`SYNFENUM` に別の値（`3,4`） |
| `psw-forest-nbeam-empty` | SP（PSW） | FOREST | `psw-forest-1beam` の入力の `N_BEAM` を空にした |
| `otf-t70-y-pa` | OTF | T70 | `otf-t70` の入力を書き換えた。方向 Y、位置角 30°、行 3〜10、OFF が2種類、較正の間隔 2、くり返し 2 |
| `otf-forest-blocks` | OTF | FOREST | `otf-forest-osjo` の入力を書き換えた。ブロックが2つ（間隔 30″）、位置角 −12.5°、行 2〜7、`PATTERN` が `1***` |
| `otf-forest-repeat` | OTF | FOREST | `otf-forest-osjo` の入力を書き換えた。くり返し 2、OFF が2種類（`1*2**`）、方向 Y、ビームの回転角 90° |

下の7つ（`psw-h40-2off` から）は、Lettuce で指示書の作成を作り直すときに、ほかのケースにない条件を確かめるために足しました（2026-12-16）。作り方はほかのケースと同じです。

### nobs がエラーで止まるケース（6）

| ケース | 止まる理由 |
|---|---|
| `error-cont-spc-h22`、`error-cont-otfc-z45`、`error-cont-rac-t70` | nobs の誤り。連続波の `continfo` を作るのに要る項目を、CSC のときしか作らない。ファイルは1つも出ない |
| `error-otf-fcal-verbatim` | 見本の `f_cal.nscan` をそのまま使った。古いキー `T_DUMP_OTF` は読まれず、`DUMP_TIME_OTF` が無いと言われる |
| `error-psw-forest-2beam` | 2 ビームの FOREST の装置の表は、ON-ON にしか使えない |
| `error-psw-h2h4tz` | 見本の `h2h4tz.ndevice` の `FE04=TZ2V` は、受信機の選択肢に無い |

### 参考：nobs の誤りを1か所直したときの出力（3）

`patched-cont-spc-h22`、`patched-cont-otfc-z45`、`patched-cont-rac-t70` は、上の連続波のエラーのケースと同じ入力です。足りない項目を空の文字列で補うように nobs を1か所直して作りました。**本物の nobs はこの出力を出しません。** 作り直すソフトで連続波をどう扱うかを決めるまでの参考です。

## まだ無いケース

- 太陽系の天体、水平座標、B1950
- 分光計の窓（SPWIN）やサブアレイを使う装置の表
- CSC のポインティング
- T70 と FOREST の組み合わせ
- 7BEE、eQ（nobs が対応していない）

本物の観測で使った入力の表と、そのとき送った出力の組が手に入れば、足していきます。
