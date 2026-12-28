# sousvideque-site

Static site for **[SousVideQue](https://sousvideque.net)** — short sous vide and BBQ videos, hosted by Chef Hank alongside the original Shorts. The channel pairs real wood smoke with precision sous vide. Some cooks smoke first, then sous vide, then finish for bark. Many recipes still go bath first, then fire. Made with AI tools. Designed by SousVideQue.

Live site: [https://sousvideque.net](https://sousvideque.net)

## What's on the site

- A homepage that explains the method, walks through the smoke-first and bath-first cook lines, and links Shorts from the [SousVideQue YouTube channel](https://www.youtube.com/channel/UCR07zdfLHMdb0ejEJ_gkJZA) (the site also uses the handle @SousVideQue). The homepage also embeds the 16:9 explainer [What is SousVideQue? Smoke First, Sous Vide Precision, Bark Finish](https://youtu.be/-8TJ0gTQJgc).
- Time-and-temp chart pages for ribeye, chicken breast, pork chop, turkey breast, salmon, and prime rib.
- A [gear](https://sousvideque.net/gear/) page, plus Amazon Associate links for tools shown in the Shorts.
- A free Thanksgiving turkey card and a pay-what-you-want holiday cheat sheet (linked from the homepage).
- A short food-safety note that points to USDA FSIS and Serious Eats sous vide guides.

## How it's built and hosted

This repo is a static HTML/CSS/JS site (no build step or package manifest). It is published with [GitHub Pages](https://docs.github.com/pages). The custom domain `sousvideque.net` is set in the repo's `CNAME` file. A `.nojekyll` file is present so GitHub Pages serves the files as-is.

The live site responds with `server: GitHub.com`, which matches that hosting.

## Repo layout

- `index.html` — homepage
- `CNAME` — `sousvideque.net`
- `ribeye-time-temp/`, `chicken-breast-time-temp/`, `pork-chop-time-temp/`, `turkey-breast-time-temp/`, `salmon-time-temp/`, `prime-rib-time-temp/` — chart pages
- `gear/` — gear page
- `images/`, `sitemap.xml`, `robots.txt`

## Links

- Live site: [sousvideque.net](https://sousvideque.net)
- YouTube channel: [UCR07zdfLHMdb0ejEJ_gkJZA](https://www.youtube.com/channel/UCR07zdfLHMdb0ejEJ_gkJZA)
- More from Hank: [aibottemplates.com](https://aibottemplates.com/)
