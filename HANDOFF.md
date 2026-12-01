# 前琰科技官网 · 运维部署交接文档（Ops Handoff）

更新日期：2026-12-01  
适用对象：`Qianyanlabs-ops`（生产主机 `106.53.42.99` / `qianyanlabs.com` 部署上线）

---

## 1. 发布概览

- **GitHub 仓库**：`https://github.com/d-dai1984/qianyan-website`（分支：`main`）
- **本地源码目录**：`/Volumes/Lexar/QianyanLabs/Qianyanlabs-offcial site/qianyan-github`
- **生产域名与目录**：`https://qianyanlabs.com/`（服务器静态根目录：`/srv/sites/qianyan/`）
- **GitHub Pages 预览**：`https://d-dai1984.github.io/qianyan-website/`
- **回滚基线提交**：`0ca1a16`（`Motion pass, layered parallax and nav alignment`）

---

## 2. 本次变更内容（相对 `0ca1a16`）

1. **`4a592aa`（`Add ICP and MPS filing numbers to footer`）**
   - 在页脚 `.footer-registration` 增加工信部 ICP 备案链接：`桂ICP备2026027283号`（指向 `https://beian.miit.gov.cn/`，`target="_blank" rel="noopener noreferrer"`）。
   - 在页脚 `.footer-registration` 增加公安备案链接（图标在前、备案号在后）：`桂公网安备45010502001286号`（指向 `https://beian.mps.gov.cn/#/query/webSearch?code=45010502001286`，`rel="noreferrer" target="_blank"`）。
   - 新增根目录静态图标文件 `beian-mps.png`（36×40 RGBA PNG，大小 `1662` 字节）。
2. **`c151505`（`Right-align footer registration block on desktop`）**
   - 在 `cobalt.css` 将桌面/平板端 `.footer-registration` 调整为右对齐（`justify-items:end;text-align:right`）；手机端（`≤640px`）保持左对齐（`justify-items:start;text-align:left`）。
   - 在 `index.html` 将全部静态资源缓存版本号统一更新为 `?v=20261201-beian2`。

---

## 3. 需发布的静态文件清单（纯静态，无构建步骤）

仅需同步以下 8 个静态文件到 `/srv/sites/qianyan/`：

- `index.html`
- `app.js`
- `styles.css`
- `dark.css`
- `studio.css`
- `cobalt.css`
- `qianyan-brand.png`
- `beian-mps.png`（本次新增）

**必须排除**（不要同步到线上 Web 目录）：`.git/`、`.ryugi/`、`docs/`、`tests/`、`*.md`、`.gitignore`、`.nojekyll`、`._*`、`.DS_Store`。

---

## 4. 给 Ops 的关键部署提示

1. **修正 `deploy.sh` 源目录路径或直接从 GitHub 拉取**  
   `Qianyanlabs-ops/deploy/deploy.sh` 第 53 行当前配置为：
   `qianyan) echo "static|CablePilot/qianyan-github|||https://qianyanlabs.com" ;;`  
   但 `/Volumes/Lexar/QianyanLabs/` 下实际目录名为 `Qianyanlabs-offcial site/qianyan-github`（注意目录名含空格与原有拼写 `offcial`）。若继续使用本地目录部署，请先修正 `deploy.sh` 中的该路径并确保带空格路径引用安全；或直接从 `https://github.com/d-dai1984/qianyan-website` 的 `main` 分支干净拉取后同步。
2. **文件权限与 AppleDouble 过滤**  
   源码当前位于 exFAT 移动硬盘（文件默认权限常为 `600` 且易产生 `._*` 文件）。上传新增的 `beian-mps.png` 及其他文件后，请务必在服务器端统一权限（目录 `755`、文件 `644`、`chown -R ubuntu:ubuntu /srv/sites/qianyan`）并排除 `._*`，否则 Caddy 会因无权限读取静态资源而把请求 fallback 为 `index.html`（返回 HTTP 200 但图片无法显示）。

---

## 5. 上线验收清单

1. **新增图标校验**：`https://qianyanlabs.com/beian-mps.png` 返回 HTTP `200`，下载字节数为 `1662`。
2. **版本与样式生效**：`https://qianyanlabs.com/` 加载 `cobalt.css?v=20261201-beian2` 与 `app.js?v=20261201-beian2`。
3. **页脚渲染与链接核查**（中文 `/` 与英文 `/?lang=en`）：
   - 右下角三行顺序为：`前琰科技（南宁）有限公司`、`桂ICP备2026027283号`、警徽图标 + `桂公网安备45010502001286号`。
   - 桌面端三行右对齐；手机端（`≤640px`）保持左对齐，无横向溢出。
   - 两条备案外链可正常新标签页打开对应官方备案网站。

---

## 6. 已完成的本地验证记录

- 全量测试：在 `qianyan-github/` 运行 `node --test "tests/*.test.mjs"`，**84/84 全部通过**（含配色 token、响应式、SVG、动效、导航、对比度校验）。
- 样式调整后回归：运行 `node --test tests/palette.test.mjs tests/responsive.test.mjs`，**15/15 全部通过**。
- 本地预览核验：在 `http://localhost:4173/` 实机浏览器核查页脚文字、图标加载与桌面端右对齐截图均正常。
