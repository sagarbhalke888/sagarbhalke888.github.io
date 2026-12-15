# Sagar Bhalke — personal site & blog

Built with Jekyll and hosted free on GitHub Pages.

## Publish a new blog post

1. Create a file in `_posts/` named `YYYY-MM-DD-your-title.md`, e.g. `_posts/2026-12-20-tide-vs-xgboost.md`
2. Start it with:

   ```
   ---
   layout: post
   title: "TiDE vs XGBoost for retail forecasting"
   tags: [forecasting, ml]
   ---
   ```

3. Write the post in Markdown below that block.
4. Commit and push (or use **Add file → Create new file** on github.com). The site rebuilds in about a minute.

Images: put them in `assets/img/` and use `![alt text](/assets/img/chart.png)`.

## Edit your profile

- Name, tagline, location and social links: `_config.yml`
- Profile, experience and skills: `index.html`
- Colors and fonts: `assets/css/style.css`
