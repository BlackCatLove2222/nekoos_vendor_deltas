# nekoos_vendor_deltas

vendor/lineage 等への nekoOS 2.0 の変更分を、ツリー内パス構造のまま
収録したリポジトリです。

- `vendor/lineage/config/version.mk` — nekoOS ブランディング（バージョン表記）
- `vendor/lineage/config/common.mk` — vim を Lineage の "Extra tools" から除外（build22 以降。MindTheGapps の GmsCore 増量で system.img が 2.5 GiB 枠を超えるため）
- `vendor/lineage/overlay/common/frameworks/base/core/res/res/drawable-*/default_wallpaper.png`
  — 既定壁紙（ピンク）
- `vendor/lineage/overlay/common/frameworks/base/core/res/res/values/config.xml`
- `vendor/apn/JP.xml` — 日本国内キャリア向け APN 追加分

適用方法は nekoos_manifest リポジトリ（local manifest の copyfile で配置します）を
参照してください。

ベースは LineageOS です。上流のライセンス表記を継承します。
