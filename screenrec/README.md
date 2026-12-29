# LegalSite

静态法律页面，可直接部署到 GitHub Pages、Cloudflare Pages、Gitee Pages 或任意静态托管服务。

## 页面

- `index.html`：法律与支持入口
- `privacy.html`：英文隐私政策
- `privacy-zh.html`：中文隐私政策
- `privacy-ja.html`：日语隐私政策
- `terms.html`：英文用户协议
- `terms-zh.html`：中文用户协议
- `terms-ja.html`：日语用户协议
- `support.html`：中英文支持与权限排查
- `styles.css`：页面样式

## 本地预览

在项目根目录运行：

```bash
python3 -m http.server 8080 -d LegalSite
```

然后打开：<http://127.0.0.1:8080>

## 修改后重新生成 HTML

法律内容的源文件在 `ScreenRec/Resources/*.md`，修改后运行：

```bash
ruby Scripts/build_legal_site.rb
```

需要本机可用的 `pandoc`。

## 部署后要填的 URL

假设部署后的站点根地址是 `https://example.com/screenrec/`，对应：

- 隐私政策：`https://example.com/screenrec/privacy.html`
- 支持页面：`https://example.com/screenrec/support.html`
- 用户协议：`https://example.com/screenrec/terms.html`

需要更新两处：

1. `ScreenRec/Info.plist`：

   ```xml
   <key>SRPrivacyPolicyURL</key>
   <string>https://example.com/screenrec/privacy.html</string>
   <key>SRSupportEmail</key>
   <string>fzxfzx5539@gmail.com</string>
   <key>SRTermsOfUseURL</key>
   <string>https://example.com/screenrec/terms.html</string>
   ```

   `SRPrivacyPolicyURL` 为空时，应用内仍然可以查看本地隐私政策，但不会显示“在线查看”按钮。

2. App Store Connect：

   - **Privacy Policy URL**：填隐私政策公网地址
   - **Support URL**：填支持页面公网地址
   - 如果使用自定义 EULA，在 App Store Connect 的 **App Information > License Agreement** 中填写；否则使用 Apple 标准 EULA。

## 说明

- 当前版本包含一个可选的一次性 ScreenRec Pro 非消耗型内购，没有订阅，因此不需要在 App Store 描述里添加自动续订 EULA 链接；标准 Apple EULA 自动适用。
- 页面中的联系邮箱是 `fzxfzx5539@gmail.com`。如果更换支持邮箱，请同时更新 Markdown 源文件、`Info.plist` 和本页面。
- 部署到公网前请确认页面中的主体名称、联系方式和生效日期符合你的实际情况。