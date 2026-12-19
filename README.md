# 双频 · 哔哩哔哩 × 抖音

一个单页静态网站：页面展示哔哩哔哩和抖音图标，点击图标或整张卡片，就会在新标签页打开对应官网。

![双频页面预览](./preview.png)

## 项目文件

| 文件 | 用途 |
| --- | --- |
| `index.html` | 完整页面。样式、图标、Favicon 和少量交互脚本全部内联，不依赖任何第三方资源或构建工具 |
| `vercel.json` | Vercel 静态部署配置与基础安全响应头 |
| `preview.png` | 页面预览图（仅 README 使用） |
| `.gitignore` | 忽略 Vercel CLI 和系统生成的临时文件 |

## 本地预览

直接双击 `index.html`，用浏览器打开即可。

## 发布到 GitHub

1. 在 GitHub 新建一个空仓库，例如 `shuangpin`，**不要**勾选自动生成 README、`.gitignore` 或 License。
2. 把本文件夹里的全部文件放到仓库**根目录**（不要多套一层文件夹）。直接能看到 `index.html` 和 `vercel.json` 就对了。

也可以在本文件夹打开终端，用 Git 推送：

```bash
git init
git add .
git commit -m "feat: add Shuangpin landing page"
git branch -M main
git remote add origin https://github.com/<你的用户名>/shuangpin.git
git push -u origin main
```

## 用 Vercel 上线

### 网页导入（推荐）

1. 登录 [Vercel](https://vercel.com/new)，选择 **Add New → Project**。
2. 连接 GitHub，找到刚才的仓库并点击 **Import**。
3. 项目设置保持默认，或按下表确认：

   | 设置项 | 填写内容 |
   | --- | --- |
   | Framework Preset | `Other` |
   | Root Directory | `./` |
   | Build Command | 留空 |
   | Output Directory | 留空 |
   | Install Command | 留空 |

4. 点击 **Deploy**，通常几十秒内完成，随后会得到 `https://<项目名>.vercel.app/`。
5. 之后向 GitHub 仓库的默认分支推送新提交，Vercel 会自动重新部署。
6. 如需绑定自己的域名，可在 Vercel 项目的 **Settings → Domains** 中添加。

### Vercel CLI（可选）

在本文件夹打开终端：

```bash
npx vercel
npx vercel --prod
```

按提示登录并确认项目设置即可；纯 HTML 站点无需填写构建命令或输出目录。

## 修改入口

- **跳转地址**：在 `index.html` 中搜索 `https://www.bilibili.com/` 或 `https://www.douyin.com/`。
- **颜色与间距**：修改 `index.html` 顶部 `<style>` 中的 CSS 变量和对应规则。
- **文字与文案**：直接修改 `index.html` 的 `<body>` 内容。
- **品牌图标**：为内联 SVG，不依赖外部图片。抖音图标由三份音符路径错位叠色绘制，哔哩哔哩图标使用电视轮廓。

## 已做检查

- 1440、1920、1366×768、1280×720、768、390、320 像素视口：无横向溢出；桌面端首屏可完整显示。
- 点击两个图标所在区域，均落在对应的整卡链接内。
- 支持键盘 Tab 聚焦、回车打开链接，带清晰的焦点样式和读屏标签。
- 支持 `prefers-reduced-motion`，减少动态效果。
- 页面自身可离线打开：没有外部字体、脚本、图片或 CDN 请求（跳转后的网站仍需联网访问）。

> 图标仅用于标识跳转目标，哔哩哔哩、抖音及相关商标归各自权利人所有。页面不收集任何用户数据，也没有后端服务。
