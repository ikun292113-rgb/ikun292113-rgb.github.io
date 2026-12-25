# IKUN Blog

基于 [Astro](https://astro.build/) 与 [Firefly](https://github.com/CuteLeaf/Firefly) 主题的个人静态博客。

## 本地开发

环境要求：Node.js >= 22、pnpm >= 11。

```bash
pnpm install
pnpm dev      # 本地预览 http://localhost:4321
pnpm build    # 构建静态站点到 dist/
pnpm preview  # 预览构建结果
```

## 写文章

```bash
pnpm new-post my-post-name
```

然后编辑 `src/content/posts/my-post-name.md`；也可以直接在 `src/content/posts/` 下新建 Markdown 文件。

文章 frontmatter 常用字段：`title`、`published`、`description`、`tags`、`category`、`image`、`draft`、`pinned`。

## 配置

所有配置都在 `src/config/`：

- `siteConfig.ts` — 站点标题、描述、URL、主题色、导航栏
- `profileConfig.ts` — 侧边栏个人信息与社交链接
- `navBarConfig.ts` — 导航菜单
- `backgroundWallpaper.ts` — 壁纸与首页横幅文字
- `commentConfig.ts` — 评论系统（Giscus / Waline / Twikoo / Artalk）

## 部署

推送到 `main` 分支会自动触发 `.github/workflows/deploy.yml`，构建并发布到 GitHub Pages：

- 站点地址：https://ikun292113-rgb.github.io/
- 仓库需保持命名为 `ikun292113-rgb.github.io`（GitHub Pages 用户站点）
- 仓库 Settings → Pages 的 Source 为 GitHub Actions

也可以手动部署到 Cloudflare Workers：`pnpm build && pnpm exec wrangler deploy`。

## 致谢

主题来自 [Firefly](https://github.com/CuteLeaf/Firefly)（基于 [Fuwari](https://github.com/saicaca/fuwari)），遵循 MIT 协议。
