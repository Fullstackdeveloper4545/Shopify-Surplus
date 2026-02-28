# Shopify Surplus Theme

This repository contains a **Shopify theme** based on the Horizon theme (version 3.2.1) provided by Shopify. It's intended for use with the Shopify Online Store 2.0 architecture and includes Liquid templates, JavaScript assets, CSS, and configuration files.

## 📁 Repository Structure

```
assets/                # JavaScript and CSS assets
blocks/                # Reusable Liquid block snippets
config/                # Theme settings and data (JSON)
layout/                # Layout templates (theme.liquid, etc.)
locales/               # Translation files
sections/              # JSON-schema-driven section templates
snippets/              # Small Liquid snippets included in templates
templates/             # Page-specific templates (e.g. product, collection)
```

### Key Files
- `config/settings_schema.json` – defines the theme settings available in the Shopify editor, including colors, typography, logo, etc.
- `config/settings_data.json` – stores user‑configured values for the settings.
- `assets/` – contains a large collection of JavaScript modules used throughout the theme (cart behavior, search, product forms, etc.).

## ⚙️ Theme Information

- **Name:** Surplus Store
- **Version:** 3.2.1
- **Author:** Shopify
- **Documentation:** https://help.shopify.com/manual/online-store/themes
- **Support:** https://support.shopify.com/

## 🚀 Development & Deployment

1. **Theme Kit / Shopify CLI**: Use [Shopify CLI](https://shopify.dev/themes/tools/cli) or Theme Kit to pull and push theme changes.
   ```bash
   shopify theme pull
   shopify theme push
   ```
2. **Editing**: Modify Liquid templates in `templates/`, `sections/`, and `snippets/`. Add or customize JavaScript in `assets/` as needed.
3. **Settings**: Update `config/settings_schema.json` to add new settings exposed to merchants. After making changes, push the theme and adjust settings via the Shopify admin.
4. **Version Control**: Commit changes regularly. Treat this repository like any other Git project.

> **Note:** This theme is written for Shopify themes and may not include a `package.json` or build step. Any additional tooling (e.g. a custom build process) would need to be added separately.

## 📌 Tips
- Use the Shopify Theme Inspector for Chrome to debug performance issues.
- Leverage sections and blocks for maximum flexibility in the theme editor.
- Keep styles in a central CSS file (`assets/base.css`) and extend as necessary.

## 🛠️ Adding Features
- New JavaScript behavior can be added under `assets/` and initialized via Liquid or data attributes.
- New sections are defined in `sections/` with accompanying schema so merchants can configure them.

## 📄 License
This theme is derived from Shopify's Horizon theme. Refer to Shopify's theme licensing terms for usage and redistribution details.

---

Feel free to customize this README further to suit your development workflow or to provide additional links to documentation or internal guidelines.