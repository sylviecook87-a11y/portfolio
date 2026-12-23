# 个人作品集网站（静态站点）

这是一个纯静态的个人作品集网站，**不需要服务器、不需要数据库**：所有页面都是 HTML/CSS/JS + 图片资源，可直接部署到任何静态托管（GitHub Pages / Netlify / Vercel / Cloudflare Pages / 自己的服务器）。

## 目录结构

```text
portfolio-site/
├── index.html              # 首页（作品集主页：关于我 / 主线案例 / 数据 / 图谱 / 问答 / 评测 / 四个工作台 / 联系）
├── case-product-desk.html  # 一页作品集（Product Desk 深读版，含 6 张截图与评测数据）
├── resume.html             # 个人简历工作台（含本地 AI 助理与简历下载）
├── kb-demo.html            # 外贸产品资料知识库 RAG Demo（17 款产品 · 30 条测试 · 缺口清单）
├── study-workbench.html    # DSH 30 天学习工作台
├── assets/                 # 截图（01-home.jpg … 06-evaluation.jpg）与简历文字版
└── README.md               # 本文件
```

## 本地预览

在 `portfolio-site` 目录里启动任意静态服务器，例如：

```bash
# 进入目录后运行（任选其一）
python -m http.server 8080
# 或 npx serve .
```

然后浏览器打开 http://localhost:8080 。

（注意：不要直接双击 index.html 用 file:// 打开——页面里的相对链接与下载按钮在 file:// 下也能用，但个别浏览器会限制；用本地服务器预览最稳。）

## 部署到网上（任选一种，5 分钟）

### 方式 A：Netlify Drop（最快，无需命令行）
1. 打开 https://app.netlify.com/drop （注册/登录一个 Netlify 账号以保留站点）
2. 把整个 `portfolio-site` 文件夹拖进页面
3. 几秒后得到一个 `https://xxx.netlify.app` 链接，直接发给面试官
4. 想改名：Site settings → Change site name

### 方式 B：GitHub Pages（免费、长期）
1. 在 GitHub 新建仓库，例如 `portfolio`（Public）
2. 把 `portfolio-site` 里的全部文件上传到仓库根目录（GitHub Desktop 客户端最方便：Add local repository → Publish）
3. 仓库 Settings → Pages → Source 选 `Deploy from a branch`，Branch 选 `main` / `root`，Save
4. 等 1 分钟，得到 `https://<你的用户名>.github.io/portfolio/`

### 方式 C：Vercel / Cloudflare Pages
- Vercel：登录 vercel.com → Add New Project → 导入 GitHub 仓库（Framework Preset 选 Other，构建命令留空，输出目录 `/`）
- Cloudflare Pages：创建项目 → Direct Upload → 上传 `portfolio-site` 文件夹

### 绑定自己的域名（可选）
在托管平台的自定义域名里填一个域名，按提示加一条 CNAME 记录即可（如 `www.你的域名.com` → 托管平台给的地址）。

## 注意事项

- **隐私**：网站与简历页已做匿名化处理：不包含姓名、手机号、邮箱、籍贯、学校与公司名称；联系方式请通过投递平台或面试沟通获取。
- **Product Desk 是动态应用**：它需要本机 Node 服务（`http://localhost:3000`），不能直接放到静态托管里运行。网站里通过 `case-product-desk.html`（一页作品集）和首页的截图 / 数据 / 真实问答示例来展示它；如果以后想要在线可交互的 Product Desk，可单独把它部署到支持 Node 的平台（如 Vercel / Railway / 自己的服务器）。
- **更新内容后**：直接改 `index.html` 或重新生成 `case-product-desk.html`；图片放在 `assets/`，用相对路径引用。
- 本目录中的 `kb-demo.html`、`resume.html`、`study-workbench.html` 是独立单文件应用，可直接作为子页面打开。
