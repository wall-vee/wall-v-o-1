# WALL-V — Modern Flat MyBB 1.8.x Theme

**WALL-V ** is a clean, flat, mobile-first MyBB 1.8.x theme featuring a deep obsidian dark-mode palette (`#090c10` / `#131820`), high-contrast `#00adef` cyan accents, and a flicker-free persistent Dark/Light switcher.

Designed to replace legacy `<table>` forum layouts with modern **CSS Grid** and **Flexbox** while remaining drop-in compatible with MyBB's Master templates and third-party plugins.

---

## ✨ Features

- **Flat 2D Aesthetic:** Clean card containers, subtle `1px` borders, and zero bloated shadows or heavy gradients.
- **Flicker-Free Dark & Light Mode:** Inline `<head>` script reads `localStorage` (`wallv_theme`) and `prefers-color-scheme` before first paint, paired with a header toggle button.
- **Grid-Based Forum Index:** Category cards arrange subforums into responsive multi-column cards showing status icons, thread/post pills, and last-post info.
- **Modernized Core Views:**
  - `forumdisplay` clean thread rows with inline moderation bar
  - `showthread` with sleek `postbit_classic` & horizontal `postbit` + horizontal star badges
  - `member_profile` dossier header with cover banner, compact KPI chips, and **Profile Overview / Staff Options** tabs
  - 2-column responsive `usercp` & `private.php` layout
  - Card-based `memberlist` & custom `redirect` / `error` pages
- **Modular CSS Architecture:** Separated into 6 clean stylesheets using `:root` CSS variables:
  - `global.css` — Color tokens, typography, buttons, inputs, pagination, core dossier utilities
  - `layout.css` — Sticky navbar, mobile hamburger drawer, breadcrumbs, category/forum grid, thread list, footer
  - `postbit.css` — Post cards, horizontal stars, quotes/codeblocks, profile hero & tabs
  - `usercp.css` — 2-column User CP / PM sidebar & memberlist cards
  - `modals.css` — Modals, alert dropdowns, member cards, redirect spinner
  - `wallv_apps.css` — Optional styling for the WALL-V plugin suite (Credits, Armory, Casino, Sportsbook, etc.)



## 🚀 Installation

1. Download `wallv-theme.xml` from the github / ecorplab.xyz 
2. Open your MyBB **Admin CP → Templates & Style → Themes → Import a Theme**.
3. Select `wallv-theme.xml`, check **Ignore Version Compatibility** if importing onto a different 1.8.x patch, and click **Import Theme**.
4. In **Themes**, click **Options → Set as Default** on **WALL-V**.

### Optional: Customizing Colors
Open **ACP → Templates & Style → Themes → WALL-V 
---
credits: ecorplab.xyz
donate: https://ko-fi.com/wall_v
