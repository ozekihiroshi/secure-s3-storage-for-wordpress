# AWS SDK 軽量化の確認記録（2026-12-20）

0.4.3 の配布工程だけを変更した非公開試験。元の composer.lock に固定した SDK 3.392.1 を一時領域に導入し、PHP-Scoper の実行前に S3 を指定して SDK 標準の removeUnusedServices を実行する。423 サービスを除外。作業用 Composer 設定を元に戻して autoload を再生成し、名前空間分離後の S3、Sts、Kms、SSO、SSOOIDC、Signin とサービス定義の配置を検査する。他プラグインの SDK との衝突試験・署名生成も合格。

再実行はリポジトリ直下で未使用の出力先を指定する。

    ODBFS3_OUTPUT_DIR="$PWD/build/sdk-lab-new" bash build-release.sh

既存の同名 ZIP は上書きしない。出力先未指定で既存の 0.4.3 ZIP がある場合に処理を開始せず、元の SHA-256 が変わらないことを確認した。

| ZIP | 圧縮バイト | 展開バイト | ファイル数 |
| --- | ---: | ---: | ---: |
| WordPress.org 公開 0.4.3 | 7,980,773 | 50,138,616 | 3,896 |
| GitHub 配布 0.4.3 | 8,280,709 | 50,138,616 | 3,896 |
| 軽量試験版 | 1,637,705 | 6,301,266 | 852 |

公開版と GitHub 版は全ファイル一致。軽量版では vendor/aws/aws-sdk-php/src 配下の 3,044 ファイルを除外し、vendor/composer の autoload_classmap.php と autoload_static.php のみ更新。他の 850 ファイルは公開版とバイト一致。

軽量版 SHA-256 は 6bd520242dbed7b8f823383f9af2fe247a3c8b8ac1897499328fd0625f04321e。

## 導入・検査

dm の外部通信を遮断した一時 WordPress 7.1.5、WP_DEBUG 有効。新規導入と従来版 0.4.3 からの同版上書きの双方で有効化と 852 ファイルのハッシュ・総数一致を確認。Plugin Check 2.2.0 は各エラー 0、警告 1。旧版で検証済みの [翻訳互換性](release-0.4.3-rc1.md) のため load_plugin_textdomain() を維持。外部更新確認の接続警告と起動待ちの DB 接続失敗は検査結果と区別した。

## 実 S3 保存・復元

community の専用 Docker 試験で WordPress 7.0 の合成データを使った。試験バケット ceri-secure-s3-storage-test の wordpress-test/direct-worker/a3c7f3a017fc/ 以下に方式ごとに新規保存。各回で保存元 DB を撤去し、別プロセスが空の場所に取得した後、外部通信できない別 DB とサイトへ復元した。

| DB 方式 | 保存確認 | 取得数 | 取得バイト | 復元確認 | 画像 |
| --- | ---: | ---: | ---: | ---: | ---: |
| native | 48 | 8 | 15,847 | 44 | 4 |
| php | 48 | 8 | 15,313 | 44 | 4 |

両方式とも合格。取得物の長さ・SHA-256・マニフェスト、実行した src/vendor の全 845 ファイルと ZIP を照合。試験コンテナとネットワークを撤去。生成した S3 資産と試験証拠は保持。ローカル記録は build/sdk-lab-20261220/ の pc.log、run.log、validation.json、cleanup.json。

定期処理はフックを明示的に起動した。ダウンロードと復元には既存の試験用ツールを使用。自動スケジュール、長期運転、公開用復元 UI、読み書きロール分離の検証は含まない。

## WordPress 7.2 の追加確認

GitHub Actions の Plugin Check が Tested up to 7.1 を旧版と判定したため、WordPress 7.2 の公式チェックサム 4,127 件を照合し、表記を更新する前に同じ軽量試験 ZIP で再確認した。

- dm の隔離試験で初回は wp-content の書込み権限不足。新しい一時領域で所有者を整え、新規導入と従来版からの上書きの双方で全 852 ファイルが一致。Plugin Check 2.2.0 は各エラー 0、既知の翻訳警告 1。
- 実 S3 試験は専用の新規実行 16b2e459a07a。既存ランナーの本体配置だけを公式 7.2 に差し替えた。native、php とも保存 48 項目、保存元 DB 撤去後に各 8 オブジェクトを取得し、画像 4 件を含む復元 44 項目に合格。取得物とマニフェストの照合、実行ファイル 845 件の照合も合格。記録は build/sdk-lab-20261220/wp72/ に保持。
- 検証後に readme.txt の Tested up to だけを 7.2 へ更新。実行コード、既存 ZIP、公開版は変更していない。
