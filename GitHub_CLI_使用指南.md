# GitHub CLI (gh) 使用指南

> 聚力铁氟龙智能科技网站项目

## 1. 环境检查

系统已安装 `gh` 2.90.0 版本，用以下命令验证：

```bash
gh --version
```

## 2. 登录 GitHub

首次使用需要登录：

```bash
gh auth login
```

按提示操作：
1. 选择 **GitHub.com**
2. 选择 **HTTPS**
3. 选择 **Login with a web browser**
4. 复制出现的 **一次性验证码**
5. 按 **Enter** 打开浏览器，粘贴验证码完成验证
6. 回车确认登录成功

验证登录状态：
```bash
gh auth status
```

## 3. 克隆仓库（首次）

```bash
# 在 D:\魏敦鹏 目录下执行
cd D:\魏敦鹏
gh repo clone weidunpeng/juli-teflon-company
```

## 4. 日常更新网站文件

```bash
# 进入本地仓库目录
cd D:\魏敦鹏\juli-teflon-company

# 1) 将编辑好的网页文件复制到仓库中（如果不在同一个目录）
copy D:\魏敦鹏\company_location.html .\

# 2) 查看当前变更状态
git status

# 3) 添加所有变更到暂存区
git add .

# 或只添加指定文件
git add company_location.html

# 4) 提交变更
git commit -m "更新：公司位置页面"

# 5) 推送至 GitHub（会自动触发 GitHub Pages 部署）
git push
```

## 5. 查看仓库和发布状态

```bash
# 查看远程仓库地址
gh repo view weidunpeng/juli-teflon-company

# 查看 Pages 部署状态
gh api repos/weidunpeng/juli-teflon-company/pages

# 查看最近的工作流运行
gh run list
```

## 6. 常用命令速查

| 命令 | 说明 |
|------|------|
| `gh auth login` | 登录 GitHub |
| `gh auth status` | 查看登录状态 |
| `gh repo clone <owner/repo>` | 克隆仓库 |
| `gh repo view <owner/repo>` | 查看仓库信息 |
| `gh run list` | 列出最近工作流 |
| `gh run watch` | 监控当前工作流 |
| `git add .` | 暂存所有变更 |
| `git commit -m "说明"` | 提交变更 |
| `git push` | 推送到 GitHub |
| `git pull` | 拉取最新代码 |

## 7. 问题排查

### 登录失败
```bash
# 清除旧认证重新登录
gh auth logout
gh auth login
```

### 推送被拒绝
```bash
# 先拉取最新代码再推送
git pull
git push
```

### 设置 Git 用户信息（如未配置）
```bash
git config --global user.name "weidunpeng"
git config --global user.email "你的邮箱@example.com"
```
