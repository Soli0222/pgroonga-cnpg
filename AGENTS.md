# AGENTS.md

## 概要

CloudNativePG で使う PGroonga のコンテナイメージを提供します。イメージのバージョンの正本は `Dockerfile` のベースイメージタグです。PostgreSQL の UID/GID 26 と、両アーキテクチャでの CNPG 検証を維持してください。

## 検証

リポジトリ直下で `python3 -m unittest discover -s tests -p 'test_*.py'` を実行すると、レジストリ認証やクラスタなしでリリース用メタデータの同期を検証できます。`shellcheck -x tests/cnpg-e2e.sh` は E2E スクリプトを静的に検査します（`lefthook install` は任意）。

Docker、kubectl、kind を使う [ローカル E2E](README.md#リリースとテスト) は、テスト専用 kind クラスタ上で実行します。稼働中のクラスタを代用せず、公開イメージの取得以外に外部アカウントや認証情報は不要です。
