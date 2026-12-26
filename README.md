# 刷题练习

把你的题库带进来，剩下的交给它：拍照一键转题、错题自动收好、考试限时模拟、AI 讲清每一道。数据只在你自己浏览器里，不用注册，打开就能刷。

纯静态刷题网站，任何人打开就能用：导入题库（txt/json/csv）、刷题练习、限时考试、错题本、收藏、学习分析、拍照转 Markdown/Word/PDF、AI 解析。

- 数据只存在访问者自己浏览器的 localStorage，不经过任何服务器。
- AI 解析与拍照识别使用访问者**自己的** API Key（DeepSeek / 豆包 / OpenAI / Ollama / 其他 OpenAI 兼容接口），站内有分步教程；Key 只存 sessionStorage，关标签页即清除。
- 零 CDN 依赖，题目文本全程纯文本渲染（防 XSS），带 CSP。
- 「外观设置」可上传自己的图片替换吉祥物/Logo（自动压缩后存 localStorage，可一键恢复默认）；背景可选冷色/暖色预设（各 5 个）或上传自己的整页背景图（自动压缩，可恢复默认）；整站为毛玻璃质感，背景透过半透明卡片和侧栏显示。

## 本地运行

直接双击 `index.html`，或：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 部署到 GitHub Pages

1. 在 GitHub 新建仓库（例如 `quiz`），把本目录文件推上去（`index.html`、`assets/`、`README.md`）。
2. 仓库 Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`、目录 `/ (root)`，保存。
3. 等一两分钟，访问 `https://<用户名>.github.io/<仓库名>/`。
4. 之后更新：改完文件 push 即可自动重新部署。

## 题库格式（txt）

```
1. 题干？
A. 选项一
B. 选项二
答案：B
解析：说明

2. 判断题题干。
答案：正确
```

json / csv 格式见站内「导入题库」页说明。
