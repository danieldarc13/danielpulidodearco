# Editing the website text

Every piece of text on the site lives in these CSV files. Open them in Excel, Google Sheets, Numbers or any text editor, change the cells, save, and reload the page.

Most files have one column per language (`en`, `fr`, `es`, or `title_en`, `title_fr`, `title_es`, …). If you leave a French or Spanish cell empty, the English text is shown instead.

| File | What it controls |
|---|---|
| `site.csv` | Your name, e-mail, LinkedIn URL, browser-tab title, search description, headshot alt text |
| `ui.csv` | Headings, intro paragraphs, navigation, buttons and small labels (`{n}` / `{m}` in `shown` are filled in automatically) |
| `capabilities.csv` | The four "What I do" cards |
| `solutions.csv` | One row per project: category, `featured` (yes/blank), technologies and methods (separated by `|`), organisation, title, overview, value |
| `solution_details.csv` | The workflow steps, contributions and highlights of each project (one row per bullet, in display order, linked by `solution_id`) |
| `experience.csv` / `experience_bullets.csv` | Jobs (first row = current job) and their bullet points, linked by `job_id` |
| `certifications.csv` | `type` is `certified` or `applied` |
| `education.csv`, `languages.csv` | Education and spoken languages (levels like `C1 · …` drive the bars) |
| `expertise.csv`, `outcomes.csv` | The expertise grid and business-outcome cards |
| `technologies.csv`, `tech_categories.csv` | The technology section; a project's technologies must be listed in `technologies.csv` |
| `methods.csv` | Names of methods/practices used in `solutions.csv` |
| `categories.csv` | Translated names of the project categories |
| `glossary.csv` | Terms that get a clickable definition wherever they appear |

## Tips

- **Saving from Excel:** choose *CSV UTF-8 (Comma delimited)* so accented characters (é, ñ, ’) survive. Semicolon-separated files also work.
- **Rows are shown in file order**, so reordering rows reorders the page.
- **Viewing locally:** browsers won't load CSV files when you double-click `index.html`. Run `python -m http.server` in the site folder and open http://localhost:8000 (or use VS Code's Live Server). On a real host (GitHub Pages, Netlify, etc.) it just works.
