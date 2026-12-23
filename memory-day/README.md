# Memory Day Legal

Static legal pages for Memory Day. They can be deployed to GitHub Pages, Cloudflare Pages, Gitee Pages, or any static hosting service.

## Pages

- `index.html` — legal landing page
- `privacy.html` — English Privacy Policy
- `privacy-zh.html` — Chinese Privacy Policy
- `terms.html` — English Terms of Use
- `terms-zh.html` — Chinese Terms of Use
- `styles.css` — shared light/dark responsive styles

## Local preview

From this folder:

```bash
python3 -m http.server 8080
```

Then open <http://127.0.0.1:8080>.

## Deploy URLs

Assuming the published base URL is `https://example.com/memory-day/`:

- Privacy Policy: `https://example.com/memory-day/privacy.html`
- Terms of Use: `https://example.com/memory-day/terms.html`
- Legal landing page: `https://example.com/memory-day/index.html`

Fill the public URLs into App Store Connect:

- **Privacy Policy URL**: the public `privacy.html` URL
- **Support URL**: the public `index.html` URL, or your own support page
- **App Information > License Agreement**: use the Apple Standard EULA, or paste your own EULA. The Terms of Use page also references the Apple Standard EULA.

## Before publishing

- Confirm the contact email (`fzxfzx5539@gmail.com`) matches the support address used in the App Store listing and the app.
- Update the effective/last-updated dates if you edit the legal text.
- Confirm the developer/publisher name and the governing-law wording match your actual business setup.
- The pages describe the current local-only version of Memory Day: no account, server, cloud sync, analytics, advertising, third-party tracking SDKs, subscriptions, or in-app purchases.
