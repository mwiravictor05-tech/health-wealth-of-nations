# The Health and Wealth of Nations 🌍

An interactive, animated visualization of global development from **1952 to 2007** — a modern recreation of Hans Rosling's famous [Gapminder](https://www.gapminder.org/) "bubble chart."

Each bubble is a country. It moves **right** as its people grow richer, and **up** as they live longer. Press play and watch the world transform.

> 🔗 **[▶ Live demo](https://mwiravictor05-tech.github.io/health-wealth-of-nations/)** — press play and watch 55 years unfold.

<!-- To add a hero image: open the live demo, take a screenshot, save it as docs/preview.png,
     then uncomment the line below. -->
<!-- ![Life expectancy vs income per person, animated by year](docs/preview.png) -->

---

## ✨ What it shows

- **X axis** — income per person (GDP per capita, log scale)
- **Y axis** — life expectancy at birth
- **Bubble size** — population
- **Bubble color** — continent

### Features
- ▶️ **Play / pause** animation through the decades, with speed control
- 🎚️ **Scrub** any year with the slider (or arrow keys)
- 🔍 **Highlight a country** to isolate it and trace its path across time
- 🟢 **Filter by continent** from the legend
- 💬 **Hover** any bubble for exact figures
- 📱 Responsive and keyboard-accessible

## 🛠️ Built with

- [**D3.js v7**](https://d3js.org/) — scales, transitions, and SVG rendering
- Vanilla HTML/CSS/JS — no build step, no framework
- Real data, parsed and visualized client-side

## 📈 The data

- **Source:** [Gapminder](https://www.gapminder.org/data/) (compiled from World Bank and UN figures)
- **Coverage:** 142 countries, every 5 years from 1952 to 2007 (1,704 observations)
- **Fields:** `country`, `year`, `pop`, `continent`, `lifeExp`, `gdpPercap`
- Stored in [`gapminder.csv`](gapminder.csv)

## 🚀 Run it locally

Because the page loads a CSV file, open it through a local web server (not by double-clicking):

```powershell
# Python 3
python -m http.server 8000
```

Then visit **http://localhost:8000** in your browser.

## 🌐 Deploy free on GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under *Build and deployment*, set **Source: Deploy from a branch**, **Branch: `main` / `root`**.
4. Save — your site goes live at `https://mwiravictor05-tech.github.io/health-wealth-of-nations/`.

## 📁 Project structure

```
health-wealth-of-nations/
├── index.html      # the whole visualization
├── gapminder.csv   # the dataset
├── LICENSE
├── .gitignore
└── README.md
```

## 🙏 Credits

- Inspired by the late **Hans Rosling** and the Gapminder Foundation's work making data come alive.
- Data © Gapminder, released under [CC BY 4.0](https://www.gapminder.org/free-material/).

---

_Built as a data-visualization portfolio project._
