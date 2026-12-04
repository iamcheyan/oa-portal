# Shifto — 社内業務管理プラットフォーム

Issue #197（[iamcheyan/chezmoi#197](https://github.com/iamcheyan/chezmoi/issues/197)）向けに作成した、IT派遣会社向け社内業務管理プラットフォームのフロントエンドプロトタイプです。

## 特徴

- バックエンド、データベース、外部APIを使わない静的サイト
- デモログイン後に7つの業務モジュールを操作可能
- 検索・フィルター、詳細モーダル、Mock保存、Toast、ログアウトを実装
- 1280pxデスクトップと390pxモバイルに対応
- GitHub Pages向けの `CNAME` を同梱

## ローカル確認

```bash
python3 -m http.server 4173
```

`http://localhost:4173/` を開いてください。

デモログイン：`admin` / `admin`

> このログインはプロトタイプの表示門戸であり、セキュリティ目的の認証ではありません。データはMockです。

## デプロイ

GitHub Pagesで `main` ブランチのルートを公開する構成です。カスタムドメインは `CNAME` に `oa.iamcheyan.com` を指定しています。
