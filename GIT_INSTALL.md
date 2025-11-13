# 📦 Git 安装指南

Git 是一个版本控制系统，用于管理代码。在部署网站之前，需要先安装 Git。

## 🍎 macOS 安装 Git

### 方法一：使用 Homebrew（推荐）

1. **安装 Homebrew**（如果还没有安装）：
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

2. **使用 Homebrew 安装 Git**：
   ```bash
   brew install git
   ```

### 方法二：使用 Xcode Command Line Tools

1. **打开终端**（Terminal）

2. **运行安装命令**：
   ```bash
   xcode-select --install
   ```

3. **按照提示完成安装**

### 方法三：从官网下载安装包

1. 访问 [git-scm.com/download/mac](https://git-scm.com/download/mac)
2. 下载 macOS 安装包
3. 双击 `.dmg` 文件安装

## ✅ 验证安装

安装完成后，在终端运行：

```bash
git --version
```

如果显示版本号（如 `git version 2.39.0`），说明安装成功！

## 🔧 首次配置 Git

安装 Git 后，需要配置您的身份信息：

```bash
# 设置用户名（使用您的真实姓名或 GitHub 用户名）
git config --global user.name "您的名字"

# 设置邮箱（使用您的 GitHub 邮箱）
git config --global user.email "your.email@example.com"

# 查看配置
git config --list
```

## 📝 下一步

安装完 Git 后，您可以：

1. **初始化 Git 仓库**（如果还没有）
2. **提交代码到 GitHub**
3. **部署到 Vercel**

---

**提示**：如果您使用的是 macOS，通常系统已经预装了 Git，可以直接使用 `git --version` 检查。

