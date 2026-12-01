# Analyst Path: Master Data & Business Analytics

A free, interactive study website for students learning **data analytics and business analytics**. It brings notes, formula explanations, cheat sheets, practice tasks and a step-by-step roadmap together in one place, with a 3D interactive homepage.

**Live website:** https://amanyadav7171.github.io/analyst-path/

**Created by Aman Yadav**

---

## Table of contents

1. [What this project is](#what-this-project-is)
2. [Who it is for](#who-it-is-for)
3. [What you can learn](#what-you-can-learn)
4. [Features](#features)
5. [How to use the website](#how-to-use-the-website)
6. [Website sections in detail](#website-sections-in-detail)
7. [Tech stack](#tech-stack)
8. [Run it on your computer](#run-it-on-your-computer)
9. [Deploy your own copy](#deploy-your-own-copy)
10. [Project structure](#project-structure)
11. [Browser support and performance](#browser-support-and-performance)
12. [Roadmap and future ideas](#roadmap-and-future-ideas)
13. [Contributing](#contributing)
14. [Author](#author)

---

## What this project is

Analyst Path is a single-page study hub built as one HTML file. It helps a beginner move from zero knowledge to a job-ready data or business analyst by following a clear order: **Excel, SQL, Power BI, Python, Statistics, then Machine Learning and AI**.

Every topic has the same learning system: definition, meaning, core concepts, formulas or syntax, diagrams, tips, common mistakes, short revision notes and key words.

## Who it is for

- Students of data analytics, business analytics, BBA, MBA, BCA, B.Tech and similar courses
- Self-learners preparing for data analyst, business analyst, BI analyst and reporting analyst roles
- Teachers who want a ready presentation and revision material for a class
- Job seekers preparing for interviews

## What you can learn

| Topic | What it covers |
| --- | --- |
| **Overview** | Definitions of data and analytics, the four types of analytics, the analytics lifecycle, data types and NOIR scales, business KPI formulas, data quality, ETL and ELT |
| **Excel** | Formulas (SUM, AVERAGE, MIN, MAX, COUNT, IF, SUMIFS, XLOOKUP, VLOOKUP, INDEX + MATCH, FILTER), PivotTables, charts, Power Query, data cleaning, shortcuts, error codes |
| **SQL** | SELECT and WHERE, aggregate functions, GROUP BY and HAVING, joins, subqueries, CTEs, CASE, window functions, DDL and DML, normalisation, star schema |
| **Power BI** | Power Query (M), data modelling, star schema, DAX (SUM, CALCULATE, DIVIDE, time intelligence), visuals, dashboard design, publishing and sharing |
| **Python** | Basics, NumPy, Pandas workflow, SQL to Pandas translation, visualisation, EDA checklist |
| **Statistics** | Mean, median, mode, SD, z-score, outliers, probability, normal distribution, correlation, regression, hypothesis testing, confidence intervals |
| **ML and AI** | Types of machine learning, workflow, evaluation metrics, overfitting, key algorithms, generative AI, prompt formula, responsible AI |
| **Career** | Choosing the right tool, interview questions and answers, portfolio projects, storytelling, study tips |

## Features

- **3D interactive homepage.** A glowing 3D map of the tools. Drag to rotate it and click any tool to open its section.
- **Tab-based navigation.** Fourteen sections that open instantly, with quick-start buttons on the first screen.
- **Notes for every topic.** The detailed notes pages, written key points, quick revision and key words for each chapter.
- **Cheat sheets.** Seven clear cheat sheet images (Overview, Excel, SQL, Power BI, Python, Statistics, ML and AI) that open full size when tapped.
- **28 flip cards for formulas.** Each card shows the syntax and what it does on the front, and where it is used and how to use it on the back.
- **Formula lab.** A live bar chart where you pick SUM, AVERAGE, MIN, MAX, COUNT or MEDIAN and see how each works. A Randomise button gives new numbers.
- **Charts and diagrams.** An animated SQL join diagram (INNER, LEFT, FULL), a Power BI star schema diagram and a revenue-by-region chart.
- **Short notes.** One-line revision notes for every formula, with a Print or save as PDF button.
- **Presentation mode.** A 29-slide viewer with a 3D flip, controlled by buttons or the arrow keys. Useful for teaching a class.
- **Practice sheet.** A sample sales dataset with a Copy as CSV button, plus tasks for Excel, SQL, Power BI and Python, each with a hidden answer.
- **12-week roadmap.** A checklist with a progress bar. Your ticks are saved in your own browser.
- **Video lessons.** Each tool links to YouTube searches for well-known channels and topics, so the links never break.
- **Light and dark mode.** The colours follow your device setting. The theme uses blue, charcoal grey, silver and a touch of burgundy.
- **Respects reduced motion.** Animations switch off for people who prefer less movement.

## How to use the website

1. Open the live website.
2. Click **Start the roadmap** and follow the weekly plan, or click a tool in the 3D scene to jump to it.
3. In each topic: read the notes, flip the formula cards, study the cheat sheet, then try the practice tasks.
4. Copy the sample dataset from the **Practice sheet** and try every task in Excel, SQL, Power BI and Python before opening the answers.
5. Use **Short notes** or **Presentation** for revision before an exam or interview.
6. Finish with **Jobs and career** to prepare your portfolio and interview answers.

**Tip:** reading alone is not enough. Practise every formula and query on real data (Kaggle, Data.gov.in, AdventureWorks, Superstore).

## Website sections in detail

| Tab | Purpose |
| --- | --- |
| 12-week plan | Weekly roadmap with tick boxes and a progress bar |
| Overview | Foundations of data and business analytics |
| Excel | Notes, formula cards, cheat sheet, topic checklist, videos |
| SQL | Notes, formula cards, cheat sheet, topic checklist, videos |
| Power BI | Notes, formula cards, cheat sheet, topic checklist, videos |
| Python | Notes, formula cards, cheat sheet, topic checklist, videos |
| Statistics | Notes, cheat sheet and quick revision |
| ML and AI | Notes, cheat sheet and quick revision |
| Formula lab | Interactive chart for statistical functions |
| Charts | SQL join diagram, star schema, revenue chart |
| Short notes | Printable one-line notes for every formula |
| Presentation | Slide viewer for teaching |
| Practice sheet | Dataset and tasks with answers |
| Jobs and career | Interview answers, portfolio projects, job-search tips |

## Tech stack

- **HTML, CSS and vanilla JavaScript** in one self-contained file
- **Three.js (r128)** for the 3D homepage, loaded from cdnjs
- **CSS 3D transforms** for flip cards, page turns and card tilt
- **Inline SVG** for charts and diagrams
- **Google Fonts (Manrope)** for typography
- **localStorage** to remember roadmap progress in the visitor's browser

There is no build step, no framework and no backend.

## Run it on your computer

1. Download or clone the repository:

   ```bash
   git clone https://github.com/AMANYADAV7171/analyst-path.git
   cd analyst-path
   ```

2. Double-click `index.html` to open it in your browser.

An internet connection is needed for the 3D library and the font. Everything else is inside the file.

## Deploy your own copy

**GitHub Pages**

1. Fork or upload `index.html` to a new repository.
2. Go to **Settings, then Pages**.
3. Set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, then click **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/<repository-name>/`.

**Other free hosts:** Netlify Drop, Vercel and Cloudflare Pages all work by uploading the file. Keep the file name as `index.html`.

## Project structure

```text
analyst-path/
├── index.html   # the complete website (code, notes pages and cheat sheets)
└── README.md    # this file
```

## Browser support and performance

- Works in current versions of Chrome, Edge, Firefox and Safari on desktop and mobile.
- The page is large (about 11 MB) because the notes pages and cheat sheets are stored inside the file, so the first load can take a few seconds on a slow connection.
- If the 3D scene cannot load, the rest of the website still works.

## Roadmap and future ideas

- Formula cards for Statistics and ML and AI
- Quizzes for each chapter
- Downloadable PDF and PowerPoint versions of the notes
- More practice datasets and mini projects
- Lighter version of the site with compressed images
- Hindi language notes

## Contributing

Suggestions are welcome. To report a mistake or suggest an improvement, open an **Issue**. To add something yourself, fork the repository, make your change and send a **Pull Request** with a short explanation.

## Author

**Aman Yadav**

- Portfolio: https://amanyadav7171.github.io/amanportfolio/
- GitHub: https://github.com/AMANYADAV7171

If this project helps you, please give the repository a star on GitHub and share it with other students.
