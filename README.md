# CodeAlert legal pages

Static pages with the public privacy policy, terms of service and account-deletion instructions for the CodeAlert Android app (contest reminders for AtCoder, CodeChef, Codeforces and LeetCode).

Badges: N/A: no CI workflow and no Docker; plain HTML.

## Demo
Live: <https://saranshnaik.github.io/codealert-legal/> (GitHub Pages, branch `main`, folder `/`). Screenshot: N/A: text-only pages.

## Problem
The app needs public URLs for its privacy policy, terms and account-deletion instructions. This repo hosts them, separate from the app's own (private) repository.

## Features
| Page | File | Content |
|---|---|---|
| Home | `index.html` | One-line description of the app and links to the three pages |
| Privacy Policy | `privacy-policy.html` | 13 numbered sections (data collected, use, recipients, retention, rights, children, advertising, contact, ...) |
| Terms of Service | `terms.html` | 13 numbered sections (acceptance, accounts, acceptable use, liability, termination, governing law, ...) |
| Delete your account | `delete-account.html` | Deleting in the app, what is deleted, what is kept, what to do without app access |

Privacy Policy and Terms carry a "Last updated" date (November 13, 2026) that is edited by hand.

## Architecture
```mermaid
flowchart LR
  A[index.html] --> B[privacy-policy.html]
  A --> C[terms.html]
  A --> D[delete-account.html]
  E[(main branch)] -->|GitHub Pages| A
```
No build step: GitHub Pages serves the files as committed (`.nojekyll` turns off Jekyll).

## Tech stack
| Part | Choice |
|---|---|
| Markup and styling | HTML with inline CSS (system font, automatic dark mode) |
| Hosting | GitHub Pages from `main` / root |
| Build, CI, Docker | None |

## Quickstart (Docker)
N/A: static files, no Docker image. See the next section to preview them.

## Local development (without Docker)
```
python -m http.server 8000
```
Run it in the repo folder and open <http://localhost:8000/>. Any static file server works; there is nothing to install or build.

## Project structure
```
.nojekyll             turns off Jekyll on GitHub Pages
index.html            home page
privacy-policy.html   privacy policy
terms.html            terms of service
delete-account.html   account deletion instructions
README.md
```

## Results / metrics
N/A: static pages, no tests or measurements.

## Limitations & roadmap
- Pages are edited by hand; there is no link or HTML check in CI.
- The "Last updated" dates must be changed manually when the text changes.
- Roadmap: N/A: none planned.

## References
- The CodeAlert Android app lives in a separate private repository.

## License
No license granted; all rights reserved.
