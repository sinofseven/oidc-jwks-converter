# Dependabot の有効化

## 目的

Rust の依存関係と GitHub Actions の更新を Dependabot で自動検出し、更新用のプルリクエストを作成できるようにする。

## 要望

Dependabot を有効にする。Renovate は削除予定。

## プラン

- `.github/dependabot.yml` に Cargo と GitHub Actions の週次更新を設定する。
- YAML を読み込み、両方の設定値と対象ファイルを検証する。

## 完了サマリー

- 完了日時 `2026-12-15T14:07:15+09:00`
- `.github/dependabot.yml` を追加し、Cargo と GitHub Actions の依存関係を週1回確認するよう設定した。
- YAML の構文、設定値、対象ファイルの存在を確認した。
- GitHub 上では設定をデフォルトブランチに反映すると更新チェックが始まる。
