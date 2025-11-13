# 🚀 部署指南

本指南将帮助您将"小小单词探险家"网站部署到互联网上，让全世界的孩子们都能访问。

## 📋 部署前检查清单

- [ ] 项目可以正常构建（`npm run build`）
- [ ] 本地预览正常（`npm run preview`）
- [ ] 所有功能测试通过
- [ ] 代码已提交到 Git 仓库（推荐 GitHub）

## 🌟 推荐部署平台对比

| 平台 | 难度 | 免费额度 | 自动部署 | 推荐度 |
|------|------|----------|----------|--------|
| **Vercel** | ⭐ 最简单 | 无限 | ✅ | ⭐⭐⭐⭐⭐ |
| **Netlify** | ⭐⭐ 简单 | 100GB/月 | ✅ | ⭐⭐⭐⭐ |
| **GitHub Pages** | ⭐⭐⭐ 中等 | 1GB | ✅ | ⭐⭐⭐ |
| **Cloudflare Pages** | ⭐⭐ 简单 | 无限 | ✅ | ⭐⭐⭐⭐ |

## 🎯 详细部署步骤

### 方法一：Vercel（最推荐）

#### 使用网页版（最简单）

1. **访问 Vercel**
   - 打开 [vercel.com](https://vercel.com)
   - 使用 GitHub 账号登录

2. **导入项目**
   - 点击 "Add New Project"
   - 选择您的 GitHub 仓库
   - Vercel 会自动检测项目配置

3. **部署设置**
   - Framework Preset: Vite
   - Build Command: `npm run build`
   - Output Directory: `dist`
   - Install Command: `npm install`

4. **点击 Deploy**
   - 等待构建完成（约 1-2 分钟）
   - 部署成功后，您会得到一个免费的域名，如：`your-project.vercel.app`

5. **自定义域名**（可选）
   - 在项目设置中添加您的自定义域名
   - Vercel 会自动配置 SSL 证书

#### 使用命令行

```bash
# 安装 Vercel CLI
npm i -g vercel

# 在项目目录下运行
vercel

# 生产环境部署
vercel --prod
```

### 方法二：Netlify

#### 使用网页版

1. **访问 Netlify**
   - 打开 [netlify.com](https://netlify.com)
   - 使用 GitHub 账号登录

2. **导入项目**
   - 点击 "Add new site" → "Import an existing project"
   - 选择您的 GitHub 仓库

3. **构建设置**
   - Build command: `npm run build`
   - Publish directory: `dist`
   - 点击 "Deploy site"

4. **完成**
   - 等待部署完成
   - 获得免费域名：`your-project.netlify.app`

#### 使用命令行

```bash
# 安装 Netlify CLI
npm i -g netlify-cli

# 登录
netlify login

# 初始化项目
netlify init

# 部署
netlify deploy --prod
```

### 方法三：GitHub Pages

#### 使用 GitHub Actions（推荐）

1. **启用 GitHub Pages**
   - 在仓库设置中，找到 "Pages"
   - Source 选择 "GitHub Actions"

2. **推送代码**
   - 项目已包含 `.github/workflows/deploy.yml`
   - 推送代码到 `main` 分支
   - GitHub Actions 会自动构建和部署

3. **访问网站**
   - 地址：`https://[你的用户名].github.io/[仓库名]/`
   - 首次部署可能需要几分钟

#### 手动部署

```bash
# 构建项目
npm run build

# 安装 gh-pages
npm install --save-dev gh-pages

# 添加部署脚本到 package.json
# "deploy": "gh-pages -d dist"

# 部署
npm run deploy
```

### 方法四：Cloudflare Pages

1. **访问 Cloudflare Pages**
   - 打开 [pages.cloudflare.com](https://pages.cloudflare.com)
   - 使用账号登录

2. **连接仓库**
   - 点击 "Create a project"
   - 连接 GitHub 仓库

3. **构建设置**
   - Framework preset: Vite
   - Build command: `npm run build`
   - Build output directory: `dist`

4. **部署**
   - 点击 "Save and Deploy"
   - 等待部署完成

## 🔧 部署后配置

### 环境变量（如需要）

如果将来需要添加环境变量：

**Vercel:**
- 项目设置 → Environment Variables

**Netlify:**
- Site settings → Environment variables

### 自定义域名

所有平台都支持自定义域名：

1. 在平台设置中添加您的域名
2. 按照提示配置 DNS 记录
3. SSL 证书会自动配置（免费）

### 性能优化

部署后可以：

1. **启用 CDN**（自动启用）
2. **压缩资源**（Vite 已自动处理）
3. **缓存策略**（平台自动配置）

## 🐛 常见问题

### 问题 1：路由 404 错误

**原因**：单页应用需要将所有路由重定向到 `index.html`

**解决**：项目已包含配置文件：
- `vercel.json` (Vercel)
- `netlify.toml` (Netlify)
- `public/_redirects` (通用)

### 问题 2：语音功能不工作

**原因**：Web Speech API 需要 HTTPS

**解决**：确保使用 HTTPS 访问（所有部署平台默认提供）

### 问题 3：构建失败

**检查**：
- Node.js 版本（推荐 18+）
- 依赖是否正确安装
- 查看构建日志中的错误信息

### 问题 4：样式丢失

**解决**：
- 确保 Tailwind CSS 配置正确
- 检查 `index.css` 是否正确导入
- 重新构建项目

## 📊 监控和维护

### 查看访问统计

- **Vercel**: Analytics 面板
- **Netlify**: Analytics 功能（需要升级）
- **Cloudflare**: 内置 Analytics

### 更新网站

1. 修改代码
2. 提交到 Git
3. 推送到仓库
4. 平台自动重新部署（如果已连接）

## 🎉 完成！

部署成功后，您就可以：

- ✅ 分享网站链接给孩子们使用
- ✅ 在任何设备上访问
- ✅ 享受自动部署的便利
- ✅ 使用免费的 HTTPS 证书

## 📞 需要帮助？

如果遇到问题：

1. 查看平台文档
2. 检查构建日志
3. 在 GitHub 提交 Issue

---

祝部署顺利！🎊

