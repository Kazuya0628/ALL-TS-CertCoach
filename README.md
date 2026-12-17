# cert-coach

<!-- SECTION:ORG_GOVERNANCE_START (共通ガバナンス領域：直接編集厳禁・ADM-PS-OrgManagement-strict同期対象) -->
<details>
<summary>📘 組織標準ガイドライン・正本ドキュメント（1.2系／クリックして展開）</summary>

本リポジトリは組織標準ガイドライン（1.2系・個人アカウント適応版）準拠の AI 協調型開発リポジトリです（利用AIは所有者が許可したものに限る。機密情報・認証情報を未許可の外部AIへ入力しない）。

- **正本ドキュメント:** [`AGENTS.md`](AGENTS.md)（開発フロー・合意ゲート・変更権限境界） / [`TECH_STACK.md`](TECH_STACK.md)（技術標準・命名規則） / [`SECURITY.md`](SECURITY.md)（脆弱性窓口・禁止事項） / [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)（設計・復旧手順） / [`docs/adr/`](docs/adr/)（設計判断記録）
- **開発・PR基本ルール:** `main` 直接プッシュ禁止。作業ブランチから PR を起票し、単体テスト同時作成・CI合格・担当者による正確性保証のうえ Squash マージ（通常ルート＝所有者確認／厳格ルート＝所有者の明示承認必須）。
- **編集境界・初期設定:** 本セクション（`ORG_GOVERNANCE`）の直接編集は禁止。案件固有の記述は下段 `PROJECT_CUSTOM` のみ編集すること（`ADM-PS-OrgManagement-strict` からの新規立ち上げ時は初期セットアップPRで `.github/CODEOWNERS` の先頭 `*` 保護行を解除する）。

</details>
<!-- SECTION:ORG_GOVERNANCE_END -->

<!-- SECTION:PROJECT_CUSTOM_START (プロジェクト個別領域：案件ごとに自由に編集) -->
This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
> 命名規則の例外: 既存リポジトリ名 `cert-coach` は改名しない（デプロイ・リンク破壊回避）。公開範囲も所有者の決定を維持する。
<!-- SECTION:PROJECT_CUSTOM_END -->
