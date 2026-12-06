---
name: "wechat-articles-deploy"
description: "Validate, commit and push changes of the wechat-article static site to auto-deploy via GitHub Pages. Invoke when editing wechat_articles/index.html (collect/delete/UI features) or when user asks to commit, push or deploy this project."
---

# wechat-articles-deploy

公众号文章收藏索引（仓库 `yizehu88/wechat-article`）的「改动 → 验证 → 提交 → 推送 → 线上确认」标准工作流。

## 项目要点

- 纯静态单文件应用：全部 HTML/CSS/JS 在 `wechat_articles/index.html`，无框架、无构建、无后端、无密钥。
- 数据源：内置 `BASE_ARTICLES` 数组 + localStorage 合并：
  - `wechat_articles:extra`：一键收录（含手动粘贴）的文章数组。
  - `wechat_articles:removed`：已删除文章的 url 数组（基础文章与收录文章统一按 url 过滤）。
- 收录/删除共用统一重渲染入口 `rerenderAll()`（renderTagFilters → renderArticles → applyActiveTagButtons → filterCards），新增交互请复用它，不要另开渲染通道。
- 外部抓取内容入库前必须 `escapeHtml()` 转义。

## 验证（提交前必做）

1. JS 语法检查：
   ```bash
   node -e "const fs=require('fs'),vm=require('vm');const h=fs.readFileSync('wechat_articles/index.html','utf8');vm.compileFunction(h.match(/<script>([\s\S]*?)<\/script>/)[1]);console.log('JS syntax OK')"
   ```
2. 本地服务 + 浏览器端到端验证（端口 8090，勿占用系统保留端口）：
   ```bash
   cd wechat_articles && python3 -m http.server 8090   # 后台运行，测完停止
   ```
   用 browser_use 代理验证核心链路：收录（手动粘贴最稳，无需外网）、单篇删除（确认框→统计-1→刷新保持）、批量删除（勾选/全选当前/清空/删除所选）、控制台无 error。
   测试前先清 localStorage 的 extra/removed 两键得到 18 篇基线；测试数据只进 localStorage，不进源文件。
3. 自动抓取依赖公共 CORS 代理（allorigins / jina / thingproxy / codetabs，10s 超时降级），沙箱内可能被出口限制拦截，失败时走「手动粘贴」兜底验证即可，不算缺陷。

## 提交与推送

1. 在 `main` 分支操作；仅 `git add` 指定文件，不用 `git add -A`。
2. 本地 git 身份（仓库级，与历史一致）：
   ```bash
   git config --local user.name "yizehu88"
   git config --local user.email "yizehu88@github.com"
   ```
3. 提交信息用 Conventional Commits，如 `feat(wechat-articles): ...` / `chore(deploy): ...`，正文中文要点列表。
4. `git push origin main` 即触发 `.github/workflows/deploy.yml` 自动部署 GitHub Pages。
5. 线上验证（Actions 通常 1-2 分钟）：
   ```bash
   curl -sS -L "https://yizehu88.github.io/wechat-article/" -o /tmp/live.html -w "%{http_code}\n" && grep -c "<新功能标记>" /tmp/live.html
   ```

## 已知坑

- 会话环境可能被重置，**未提交改动会丢失**：功能完成应尽快提交；若发现工作树干净但预期有改动，先确认是否被重置，再按本文重新实现。
- `gh` 登录态在沙箱可能失效或 GitHub API 限流，此时用 `git ls-remote origin` + 直接 curl 线上页面验证，不要卡在 gh 认证上。
- 只重新触发部署而无新改动时，用空提交：`git commit --allow-empty -m "chore(deploy): 触发 GitHub Pages 重新部署"`。
