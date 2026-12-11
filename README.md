# Warm Nest Games 官網

- `site/` 是網站本體，推到 `main` 就會自動部署到 Cloudflare Pages（專案名 `warmnest-site`，網址 warmnestgames.com）。
- 各作品介紹頁放在 `site/<作品>/`：`spinopolis/`、`bagholder/`、`worry-office/`、`memorial/`。每個資料夾只改自己的，放 `index.html`（中文）、`en/`、`ja/` 與 `assets/`。
- 首頁作品卡片會自動讀取 `site/<作品>/assets/cover.webp` 當封面。
