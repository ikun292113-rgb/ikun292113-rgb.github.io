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

推荐 **Cloudflare Pages**：连接 GitHub 仓库后填写

- 框架预设：Astro
- 构建命令：`pnpm run build`
- 输出目录：`dist`
- 安装命令：`pnpm install`

部署后把 `src/config/siteConfig.ts` 中的 `site_url` 改成实际域名。

也可以使用仓库内置的 GitHub Pages 工作流（`.github/workflows/deploy.yml`，推送到 `main` 分支触发），或部署到 Vercel（已附 `vercel.json`）。

## 致谢

主题来自 [Firefly](https://github.com/CuteLeaf/Firefly)（基于 [Fuwari](https://github.com/saicaca/fuwari)），遵循 MIT 协议。
