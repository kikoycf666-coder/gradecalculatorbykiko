<p align="right">
  <a href="README.md"><img src="assets/language-en.svg" alt="English" height="28"></a>
  <a href="README.zh-CN.md"><img src="assets/language-zh-active.svg" alt="简体中文" height="28"></a>
</p>

# Grade Calculator

给复杂 syllabus 用的成绩计算器。输入课程的各项组成，或者把 syllabus 拖进来让 AI 填好，就能看到当前成绩，以及想拿到目标等级还需要的准确平均分。

**在线体验：** https://kikoycf666-coder.github.io/gradecalculatorbykiko/ （免费，不用注册）

![目标规划（示例数据）](docs/planner.png)

## 功能

- **拖入 syllabus 自动填表。** 支持截图、PDF、Word、Excel、PowerPoint 和文本文件，也可以用 ⌘V 粘贴。AI 会读取评分构成和等级分数线，填进表格。
- **两种模式。** *By weight %* 按 syllabus 的百分比算（作业 20%、期末 35%……）；*By points* 适合按总分计分的课。
- **目标预测。** 选一个目标等级，就能看到剩余部分需要的平均分。数字颜色表示难度，从红（难）到绿（容易）。
- **当前成绩一目了然：** 目前的平均分、等级，以及已出分的比例。等级颜色从绿（A）到红（F）。
- **自定义等级分数线。** 可以改成和你的课一致。
- **输入框里能直接算。** 输入 `45/50*100` 或 `88+2`，会自动算出结果。
- **保存课程。** 内容会自动保存，也可以给多门课命名存档，随时切换。
- **累计 GPA。** 添加学期、课程、等级和学分，按 4.0 制算出总 GPA。

![累计 GPA 页面（示例数据）](docs/cumulative-gpa.png)

## 为什么做这个

当 syllabus 里有几十个小作业时，算“期末要考多少分”很麻烦。这个工具用直接的输入和输出，代替手动试算和反复问 AI。

## 工作原理

```
你的浏览器 ──(文件转成图片 / PDF / 文本)──► Cloudflare Worker ──► Claude API
     ▲                                                          │
     └──────────────── 课程组成 + 等级分数线 (JSON) ────────────┘
```

- `index.html` 就是整个应用：单个页面，不需要构建。成绩和保存的课程存在浏览器的 `localStorage` 里。
- Word、Excel 和 PowerPoint 文件在浏览器里转成文本，图片和 PDF 原样发送。
- `proxy/` 是一个小型 Cloudflare Worker，负责把识别请求转发给 Claude。API key 存成 Worker secret，不会出现在页面里。它只接受来自本站的请求，并且限流（每位访客每分钟 5 次，总共每分钟 30 次）。

## 自己部署

计算器可以离线使用，用浏览器打开 `index.html` 就行。只有识别 syllabus 才需要代理。

1. 安装 [Node.js](https://nodejs.org)，然后运行：
   ```bash
   cd proxy
   npm install
   npx wrangler login
   npx wrangler secret put ANTHROPIC_API_KEY   # 提示时粘贴 console.anthropic.com 里的 key
   ```
2. 在 `proxy/wrangler.toml` 里，把 `ALLOWED_ORIGINS` 设成你的网站地址。
3. 运行 `npx wrangler deploy`，再把它输出的 Worker 网址填进 `index.html` 的 `AI_PROXY_URL`。

本地测试时，在 `proxy/.dev.vars`（已被 git 忽略）里写上 `ANTHROPIC_API_KEY=…` 和 `ALLOWED_ORIGINS=http://localhost:5173`，然后运行 `npm run dev`。

## 隐私

- 成绩和保存的课程只留在你自己的浏览器里，没有账号，服务器也不存储。
- 拖进来识别的文件会经代理发给 Anthropic 的 API 读取，代理不保存。不想被这样处理的内容请不要上传。
- AI 识别可能出错，请对照 syllabus 检查填好的权重。
- 本项目与 Anthropic 无关联。

## 许可证

MIT，见 [LICENSE](LICENSE)。
