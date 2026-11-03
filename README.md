# Grade Calculator

A grade tracker for complicated syllabi. Enter your course components, or drop the syllabus in and let AI fill them out. It shows your current grade and the exact average you still need to reach a target grade.

**Try it:** https://kikoycf666-coder.github.io/gradecalculatorbykiko/ (free, no sign-up)

![Target Planner with sample data](docs/planner.png)

[中文说明在下面](#中文说明)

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

---

## 中文说明

**Grade Calculator** 是一个给复杂 syllabus 用的成绩计算器：输入各项作业、考试的权重和分数，或者直接把 syllabus 拖进来让 AI 自动填好，就能看到当前成绩，以及想拿到目标等级、剩下的部分平均要考多少。

**网址**：https://kikoycf666-coder.github.io/gradecalculatorbykiko/ （免费，不用注册）

**主要功能**

- 拖入 syllabus 自动填表：支持截图、PDF、Word、Excel、PPT、文本，也可以直接 ⌘V 粘贴
- 两种模式：按权重 %（By weight %）或按总分（By points）
- 选目标等级，算出剩余部分需要的平均分；颜色表示难度，红色最难、绿色最简单
- 当前平均分、等级、已出分比例一目了然；等级颜色从 A 绿到 F 红
- 可以自定义等级分数线
- 输入框里可以直接写算式，比如 `45/50*100`
- 自动保存，也可以给课程命名存档，随时切换
- 累计 GPA：按学期添加课程、等级、学分，按 4.0 制计算

**隐私**：成绩和存档只保存在你自己的浏览器里，没有账号，服务器也不存。拖进来识别的文件会经代理发给 Anthropic 的 API 读取，代理本身不保存。AI 识别可能出错，请对照 syllabus 检查权重。

**自己部署**：见上面英文的 *Run your own copy*。API key 存在 Cloudflare Worker 的 secret 里，不会出现在网页中。
