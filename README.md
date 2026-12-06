# Portfolio-web-development

Web development practice from 2021 and 2022: an early personal portfolio site and several static HTML, CSS and JavaScript pages.

GitHub Pages serves this repository, so the folder and file names below are also URL paths. The repository name is kept as is so that those links keep working.

## Contents

| Path | What it is |
| --- | --- |
| `Ajinkya's Portfolio/` | Personal portfolio page (2022), built on the iPortfolio Bootstrap template by BootstrapMade. The contact form needs BootstrapMade's PHP email library, which is not included, so it does not send mail |
| `FOXYFLIX-booking app/` | Landing page and login page for a fictional anime streaming site |
| `Free blog.html`, `blog.css` | Static blog landing page with a login form (layout practice, no backend) |
| `GDP.html` | HTML table practice page |
| `Memory-Matching-Game-main/` | A copy of [Memory Matching Game](https://github.com/vectorstatic/Memory-Matching-Game) by vectorstatic, kept for study. See its own README |
| `tourism_website/` | Travel landing page under the MIT license of Pritam Sarbajna (see its `LICENSE`) |

## Tech stack

HTML, CSS, JavaScript, Bootstrap 5, AOS, Bootstrap Icons. No build step.

## How to run

Open any `.html` file in a browser, or serve the repository root locally:

```bash
python -m http.server 8000
# then open http://localhost:8000/Ajinkya's%20Portfolio/
```

## Notes

- These are early learning exercises and are superseded by the newer [Portfolio](https://github.com/invincible2511/Portfolio) repository.
- Vendor libraries are committed under `Ajinkya's Portfolio/assets/vendor/`.
- `FOXYFLIX-booking app/` includes an Apache-2.0 `LICENSE` file and a Jekyll `_config.yml` left over from a standalone GitHub Pages setup.
