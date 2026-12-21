# Ozeki Database Backup for S3 0.4.4 / 公開記録

[WordPress.org](https://wordpress.org/plugins/ozeki-database-backup-for-s3/) · [Public ZIP](https://downloads.wordpress.org/plugin/ozeki-database-backup-for-s3.0.4.4.zip) · [GitHub release](https://github.com/ozekihiroshi/secure-s3-storage-for-wordpress/releases/tag/v0.4.4)

- Git source `fcf0f7e6711fbfa580ac6e5f92ec6b772f24e44e`
- SVN trunk r3882399, tags/0.4.4 r3882405 copied from trunk@3882399
- Published ZIP 1585084 bytes, SHA-256 `949020b2ad52a82484e767b9d7f32566ff858cca9295c47f5eb67ace1eb61b18`
- All 852 files match the [verified candidate](release-0.4.4-verification.md). The 0.4.3 archive contained 3,896 files.
- The isolated WordPress 7.2 update from 0.4.3 retained activation, test settings and backup history. Both S3 clients loaded alongside Resilience 0.3.12. The [real S3 tests](sdk-packaging-20261220.md) used the earlier build with the same runtime code.

公開版の全852ファイルを候補と照合しました。dm の隔離環境で旧版から更新し、設定とバックアップ履歴の試験データが一致することを確認しました。本番サイトや既存のバックアップは使用していません。

Plugin Check 2.2.0 reported zero errors and one existing warning for `load_plugin_textdomain()`. WordPress update checks could not reach WordPress.org inside the isolated network.
