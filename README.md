# 🌲 小小单词探险家 (Little Word Explorers)

一个专为4岁儿童设计的交互式英语单词学习网站，以森林探险为主题，通过有趣的游戏帮助孩子们学习英语单词。

## ✨ 功能特点

### 🗺️ 森林地图
- 卡通风格的森林地图界面
- 多个学习站点（动物站、水果站、颜色站、交通工具站等）
- 点击站点进入相应的单词学习游戏

### 🎮 单词学习游戏
每个单词学习模块包含三个游戏环节：

1. **情境导入**
   - 可爱的向导角色引导
   - 清晰的单词展示和真人发音

2. **听音辨图**
   - 播放单词发音
   - 从多个图片中选择正确答案
   - 即时反馈和鼓励

3. **连连看/拖拽配对**
   - 将图片与单词进行配对
   - 培养视觉识别能力

4. **单词描画**
   - 点击字母完成单词描画
   - 增强记忆和书写认知

### 🏆 奖励机制
- 完成单词学习获得星星奖励
- 成就系统展示学习成果
- 解锁新的学习站点

### 👨‍👩‍👧 家长区域
- 查看孩子的学习进度
- 统计学习数据（星星数、完成单词数、学习时间）
- 各站点完成情况展示

## 🎨 视觉设计

- **色彩**：高饱和度的暖色调，明亮活泼
- **字体**：圆润易读的卡通字体
- **动画**：流畅可爱的2D动画效果
- **界面**：简洁明了，按钮大而易点击

## 🚀 快速开始

### 安装依赖

```bash
npm install
```

### 开发模式

```bash
npm run dev
```

在浏览器中打开 `http://localhost:5173` 查看网站。

### 构建生产版本

```bash
npm run build
```

构建文件将输出到 `dist` 目录。

### 预览生产版本

```bash
npm run preview
```

## 🛠️ 技术栈

- **React 18** - UI框架
- **TypeScript** - 类型安全
- **Vite** - 构建工具
- **Tailwind CSS** - 样式框架
- **React Router** - 路由管理
- **Web Speech API** - 语音合成

## 📁 项目结构

```
src/
├── components/          # 组件
│   └── WordLearningGame.tsx
├── pages/              # 页面
│   ├── HomePage.tsx
│   ├── StationPage.tsx
│   ├── AchievementsPage.tsx
│   └── ParentPage.tsx
├── data/               # 数据
│   └── stations.ts
├── types/              # 类型定义
│   └── index.ts
├── utils/              # 工具函数
│   ├── storage.ts
│   └── speech.ts
├── App.tsx             # 主应用组件
├── main.tsx            # 入口文件
└── index.css           # 全局样式
```

## 🎯 使用说明

1. **开始学习**：在首页点击任意已解锁的站点
2. **学习单词**：按照游戏提示完成三个环节
3. **获得奖励**：完成单词学习获得星星
4. **查看成就**：点击"我的成就"查看获得的徽章
5. **家长查看**：点击"家长入口"查看学习进度

## 🌐 部署到生产环境

项目已配置好多种部署平台的配置文件，您可以选择任一平台进行部署：

### 方式一：Vercel 部署（推荐，最简单）

1. **安装 Vercel CLI**（可选，也可以直接使用网页版）：
   ```bash
   npm i -g vercel
   ```

2. **部署**：
   ```bash
   vercel
   ```
   或者访问 [vercel.com](https://vercel.com)，使用 GitHub 账号登录，导入项目即可自动部署。

3. **自动部署**：连接 GitHub 仓库后，每次推送到 main 分支都会自动部署。

### 方式二：Netlify 部署

1. **安装 Netlify CLI**（可选）：
   ```bash
   npm i -g netlify-cli
   ```

2. **部署**：
   ```bash
   netlify deploy --prod
   ```
   或者访问 [netlify.com](https://netlify.com)，拖拽 `dist` 文件夹到网页即可。

3. **自动部署**：连接 GitHub 仓库后，每次推送都会自动部署。

### 方式三：GitHub Pages 部署

1. **配置仓库**：
   - 在 GitHub 仓库设置中启用 GitHub Pages
   - 选择 Source 为 "GitHub Actions"

2. **自动部署**：
   - 推送代码到 `main` 分支
   - GitHub Actions 会自动构建并部署
   - 部署完成后，网站地址为：`https://[你的用户名].github.io/[仓库名]/`

3. **手动部署**：
   ```bash
   npm run build
   # 将 dist 目录内容推送到 gh-pages 分支
   ```

### 方式四：Cloudflare Pages

1. 访问 [Cloudflare Pages](https://pages.cloudflare.com/)
2. 连接 GitHub 仓库
3. 构建设置：
   - 构建命令：`npm run build`
   - 构建输出目录：`dist`
4. 点击部署即可

### 部署前准备

1. **构建项目**：
   ```bash
   npm run build
   ```

2. **测试构建结果**：
   ```bash
   npm run preview
   ```

3. **检查 dist 目录**：确保所有文件都正确生成

### 部署后验证

- ✅ 检查所有路由是否正常工作
- ✅ 测试语音功能（需要 HTTPS）
- ✅ 检查响应式设计在不同设备上的表现
- ✅ 验证本地存储功能

## 📝 注意事项

- 网站使用浏览器的本地存储保存学习进度
- 语音功能需要浏览器支持 Web Speech API，且需要 HTTPS 环境
- 建议在 Chrome、Edge 等现代浏览器中使用
- 部署后建议使用 HTTPS，以确保所有功能正常工作

## 🎨 自定义

### 添加新的学习站点

在 `src/data/stations.ts` 中添加新的站点配置：

```typescript
{
  id: 'new-station',
  name: 'New Station',
  chineseName: '新站点',
  icon: '🎨',
  color: 'bg-pink-400',
  position: { x: 50, y: 50 },
  unlocked: true,
  words: [
    // 添加单词...
  ],
}
```

### 修改解锁条件

在 `src/pages/HomePage.tsx` 中修改站点解锁逻辑。

## 📄 许可证

MIT License

## 👨‍💻 开发

欢迎提交 Issue 和 Pull Request！

---

Made with ❤️ for little word explorers

