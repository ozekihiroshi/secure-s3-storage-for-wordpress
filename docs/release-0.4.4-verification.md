# SDK軽量化版の公開前確認 2026-12-20

両製品の同時更新試験の記録。正式公開前の候補を対象とした。

| 製品 | WordPress.org 公開版 | 候補 | ZIP バイト | ファイル数 | Plugin Check 2.2.0 |
|---|---|---|---:|---:|---|
| Ozeki Resilience | 0.3.11 | 0.3.12 | 1440862 | 778 | エラー0、警告0 |
| Ozeki Database Backup for S3 | 0.4.3 | 0.4.4 | 1637760 | 852 | エラー0、警告1 |

各製品のバージョン、Stable tag、Changelog を更新。直前に実 S3 で検証した軽量試験版と展開内容を比較し、差分はエントリーポイントのバージョン行と readme.txt に限定。実行器は旧配布物の全72ファイルと現行ソースを比較し、一致した旧配布物を新しいファイル名で複製。

dm 専用 Docker の外部通信を遮断した WordPress 7.2、WP_DEBUG 有効。両公開版を同時に有効化し、Resilience、S3バックアップの順で WP-CLI の plugin install --force により更新した。公開版と候補の全ファイルの SHA-256 と総数を各段階で照合。更新前、片方更新後、両方更新後に試験用設定・記録モード・バックアップ履歴のハッシュ一致を確認。両SDKの読込み元、GetObject と PutObject の定義を確認。既存サイトの原本、履歴、バックアップには接続していない。

翻訳互換性用の load_plugin_textdomain 警告を維持。隔離環境での WordPress.org 更新照会の通信警告は検査結果と分けた。この試験で実S3への転送、復元、本番更新、公開は行っていない。試験用コンテナと一時コピーは撤去。

## 配布候補の SHA-256

    dcac6c0aea5298a4f53adcdf8fa4ab21da28d4b4f629c8dbcc222838adeb4503  ozeki-database-backup-for-s3-0.4.4.zip
    92ba078776f2c29f97d9bb5fba278003cea7c719f657e3056953d94e187869dc  ozeki-resilience-0.3.12.zip
    9b37f4d2f23fc6e4848913032f2cd7dbf6abd961d8e0283e16bb46ca291bc482  ozeki-resilience-worker-0.3.12.tar.gz
