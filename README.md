<p align="right">
  <a href="README.md"><img src="assets/language-en-active.svg" alt="English" height="28"></a>
  <a href="README.zh-CN.md"><img src="assets/language-zh.svg" alt="简体中文" height="28"></a>
</p>

# Grade Calculator

A grade tracker for complicated syllabi. Enter your course components, or drop the syllabus in and let AI fill them out. It shows your current grade and the exact average you still need to reach a target grade.

**Try it:** https://kikoycf666-coder.github.io/gradecalculatorbykiko/ (free, no sign-up)

![Target Planner with sample data](docs/planner.png)

## Features

- **Drop your syllabus to fill it in.** Add a screenshot, PDF, Word, Excel, PowerPoint or text file, or paste with ⌘V. AI reads the grading breakdown and grade scale and fills in the table.
- **Two modes.** *By weight %* follows the syllabus percentages (Homework 20%, Final 35%…). *By points* works for courses graded on total points.
- **Target forecasting.** Pick the grade you're aiming for and see the average you need on the remaining items. The number is colored by difficulty, from red (hard) to green (easy).
- **Current grade at a glance:** your average so far, letter grade and how much of the course is graded. Grades are colored from green (A) to red (F).
- **Custom grade scale.** Edit the cutoffs to match your course.
- **Math in any box.** Type `45/50*100` or `88+2` and it gets calculated.
- **Saved courses.** Your work autosaves, and you can name and save several courses to switch between.
- **Cumulative GPA.** Add semesters, classes, grades and credits to get your overall GPA on a 4.0 scale.

![Cumulative GPA tab with sample data](docs/cumulative-gpa.png)

## Why I built this

Calculating "what I need on the final" is a hassle when a syllabus has dozens of small assignments. This tool replaces manual trial and error and repetitive AI prompting with a straightforward input-output interface.

## How it works

```
your browser ──(files turned into images / PDF / text)──► Cloudflare Worker ──► Claude API
     ▲                                                          │
     └────────────────── course components + grade scale (JSON) ┘
```

- `index.html` is the whole app: a single page with no build step. Grades and saved courses are kept in your browser's `localStorage`.
- Word, Excel and PowerPoint files are converted to text in the browser. Images and PDFs are sent as they are.
- `proxy/` is a small Cloudflare Worker that forwards recognition requests to Claude. The API key is stored as a Worker secret, so it never appears in the page. It only accepts requests from this site, and it is rate-limited (5 requests per minute per visitor, 30 per minute overall).

## Run your own copy

The calculator works offline. Just open `index.html` in a browser. Only syllabus recognition needs the proxy.

1. Install [Node.js](https://nodejs.org), then:
   ```bash
   cd proxy
   npm install
   npx wrangler login
   npx wrangler secret put ANTHROPIC_API_KEY   # paste your key from console.anthropic.com when asked
   ```
2. In `proxy/wrangler.toml`, set `ALLOWED_ORIGINS` to the address of your site.
3. `npx wrangler deploy`, then put the Worker URL it prints into `AI_PROXY_URL` in `index.html`.

To test locally, put `ANTHROPIC_API_KEY=…` and `ALLOWED_ORIGINS=http://localhost:5173` in `proxy/.dev.vars` (it's git-ignored) and run `npm run dev`.

## Privacy

- Your grades and saved courses stay in your own browser. There is no account and no server-side storage.
- Files you drop in for recognition are sent through the proxy to Anthropic's API to be read, and the proxy does not keep them. Don't upload anything you wouldn't want processed that way.
- AI recognition can make mistakes, so check the filled-in weights against your syllabus.
- This project is not affiliated with Anthropic.

## License

MIT. See [LICENSE](LICENSE).
