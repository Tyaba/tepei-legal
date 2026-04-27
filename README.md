# tepei-legal

`*.tepei.net` 配下の各サブドメインで共有する法務・運営者情報の **Single Source of Truth**。

## 構成

- `privacy.md` — プライバシーポリシー
- `terms.md` — 利用規約
- `about.md` — 運営者情報

## 利用方法

各下流リポジトリで Git submodule として参照する。

```bash
# 例: tyaba-page で
git submodule add https://github.com/Tyaba/tepei-legal.git legal
```

## 更新フロー

1. このリポジトリでファイルを編集 → commit / push
2. 各下流リポジトリで:

   ```bash
   git submodule update --remote legal
   git commit -am "chore: bump tepei-legal to <sha>"
   git push
   ```

3. 各サイトを再デプロイ

## 利用先サイト

| サイト | リポジトリ | レンダリング |
|---|---|---|
| tepei.net | Tyaba/tyaba-page | SvelteKit (master, canonical 元) |
| accounting.tepei.net | Tyaba/takina | SvelteKit (canonical → tepei.net) |
| wakete.tepei.net | tepein/libra | Next.js (canonical → tepei.net) |

## ライセンス

このリポジトリは個人サービスの法務文書を管理する目的のもので、内容のコピー利用は想定していません。
