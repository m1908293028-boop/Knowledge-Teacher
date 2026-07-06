# Git 安装与 GitHub 上传指南

## 第一步：安装 Git

### Windows 系统

1. 访问 Git 官网：https://git-scm.com/download/win
2. 下载 Windows 版本的安装程序
3. 运行安装程序，按照默认选项安装
4. 安装完成后，打开命令提示符或 PowerShell，输入以下命令验证安装：
   ```bash
   git --version
   ```

### macOS 系统

使用 Homebrew 安装：
```bash
brew install git
```

或者访问 https://git-scm.com/download/mac 下载安装程序

### Linux 系统

Ubuntu/Debian：
```bash
sudo apt-get update
sudo apt-get install git
```

CentOS/RHEL：
```bash
sudo yum install git
```

## 第二步：配置 Git

安装完成后，打开终端（Windows 上是 Git Bash 或 PowerShell），运行以下命令配置用户信息：

```bash
git config --global user.name "你的GitHub用户名"
git config --global user.email "你的GitHub邮箱"
```

## 第三步：在 GitHub 上创建仓库

1. 登录 GitHub：https://github.com
2. 点击右上角的 "+" 号，选择 "New repository"
3. 填写仓库信息：
   - Repository name: `opencode-knowledge-teacher`
   - Description: `A knowledge teaching skill for OpenCode`
   - 选择 Public（公开）
   - 不要勾选 "Add a README file"（我们已经有了）
4. 点击 "Create repository"

## 第四步：上传项目到 GitHub

打开终端，进入 skill 目录：

```bash
cd "C:\Users\19082\Desktop\study\Agent Study\.opencode\skills\knowledge-teacher"
```

### 初始化 Git 仓库

```bash
git init
```

### 添加所有文件

```bash
git add .
```

### 提交文件

```bash
git commit -m "Initial commit: Knowledge Teacher Skill"
```

### 连接到 GitHub 仓库

将下面的 `your-username` 替换为你的 GitHub 用户名：

```bash
git remote add origin https://github.com/your-username/opencode-knowledge-teacher.git
```

### 推送到 GitHub

```bash
git branch -M main
git push -u origin main
```

## 第五步：验证上传

1. 访问你的 GitHub 仓库页面：`https://github.com/your-username/opencode-knowledge-teacher`
2. 确认所有文件都已上传成功
3. 检查 README.md 是否正确显示

## 常见问题

### 问题1：推送时要求输入用户名和密码

GitHub 已经不支持使用密码推送，需要使用 Personal Access Token：

1. 访问 GitHub Settings → Developer settings → Personal access tokens → Tokens (classic)
2. 点击 "Generate new token"
3. 选择权限：勾选 `repo`（完整仓库访问权限）
4. 生成 token 并复制
5. 推送时使用 token 作为密码

### 问题2：git 命令不可用

确保 Git 已正确安装并添加到系统 PATH：
1. 重新打开终端
2. 如果仍然不可用，尝试使用 Git Bash（安装 Git 时会自动安装）

### 问题3：中文文件名显示问题

Git 默认支持 UTF-8，如果遇到中文文件名问题，可以运行：
```bash
git config --global core.quotepath false
```

## 后续更新

如果以后修改了文件，可以使用以下命令更新 GitHub 仓库：

```bash
git add .
git commit -m "Update: 描述你的修改"
git push
```

## 其他 Git 平台

除了 GitHub，你也可以将项目上传到其他 Git 平台：

### GitLab

1. 访问 https://gitlab.com 创建账号
2. 创建新项目
3. 使用类似的命令推送：
   ```bash
   git remote add origin https://gitlab.com/your-username/opencode-knowledge-teacher.git
   git push -u origin main
   ```

### Gitee（码云）

1. 访问 https://gitee.com 创建账号
2. 创建新仓库
3. 推送：
   ```bash
   git remote add origin https://gitee.com/your-username/opencode-knowledge-teacher.git
   git push -u origin main
   ```

## 完成

恭喜！你的 Knowledge Teacher Skill 已经开源了。现在其他人可以通过 GitHub 访问和使用你的 skill。
