# 聚力铁氟龙公司网站 — GitHub 完整部署手册

> 整理时间：2026-05-08
> 原始资料位置：`D:\聚力铁氟龙公司网站\`

---

## 一、项目概况

| 项目 | 内容 |
|------|------|
| 公司名称 | 聚力铁氟龙智能科技（佛山）有限公司 |
| 地址 | 广东省佛山市顺德区勒流江义大道东五路10号 |
| 董事长 | 魏亚炎 |
| 电话 | 13825590082 |
| 网站文件 | `聚力铁氟龙公司简介.html`（主站）、`company_location.html`（位置导航） |

### 网站功能
- ✅ 公司信息展示 + 发展历史时间线
- ✅ 产品展示（铁氟龙不粘涂层、防腐涂层、食品模具涂层等）
- ✅ 访客记录系统（localStorage 本地存储）
- ✅ 主题切换（6种主题风格）
- ✅ 响应式设计（电脑/平板/手机）
- ✅ 地图导航（高德/百度/Google）

---

## 二、已安装的 GitHub CLI

```
gh version 2.90.0 (2026-04-16)
```

**当前状态：未登录** ❌（首次使用需要先登录）

---

## 三、GitHub CLI 使用步骤

### 3.1 登录 GitHub

```powershell
gh auth login
```

按提示操作：
1. 选择 `GitHub.com`
2. 选择 `HTTPS`
3. 选择 `Login with a web browser`
4. 复制出现的验证码
5. 按 Enter 打开浏览器，粘贴验证码完成登录
6. 返回终端，回车确认

验证是否成功：
```powershell
gh auth status
```

### 3.2 在 GitHub 网页上创建仓库

1. 打开浏览器访问：https://github.com/new
2. 填写：
   - **仓库名**：`juli-teflon-website`
   - **描述**：聚力铁氟龙智能科技公司网站
   - **公开**（Public）
   - **不要**勾选 README、.gitignore、license
3. 点击 `Create repository`

### 3.3 克隆仓库到本地

```powershell
cd D:\魏敦鹏
gh repo clone weidunpeng/juli-teflon-website
# 如果仓库名不同，改成实际的
```

### 3.4 复制网站文件到仓库

```powershell
# 进入仓库目录
cd D:\魏敦鹏\juli-teflon-website

# 复制主站文件
copy "D:\聚力铁氟龙公司网站\聚力铁氟龙公司简介.html" .
copy "D:\聚力铁氟龙公司网站\company_location.html" .
copy "D:\聚力铁氟龙公司网站\README.md" .
copy "D:\聚力铁氟龙公司网站\website_config.json" .

# 复制图片和背景文件夹
Copy-Item "D:\聚力铁氟龙公司网站\images" .\images -Recurse
Copy-Item "D:\聚力铁氟龙公司网站\backgrounds" .\backgrounds -Recurse

# 查看状态
git status
```

### 3.5 提交并推送

```powershell
git add .
git commit -m "初始提交：聚力铁氟龙智能科技公司网站"
git branch -M main
git push -u origin main
```

### 3.6 启用 GitHub Pages

1. 在浏览器打开仓库页面
2. 点击 **Settings** → **Pages**
3. **Source** 选：`Deploy from a branch`
4. **Branch** 选：`main` → `/ (root)`
5. 点击 **Save**
6. 等待 1-2 分钟部署完成

### 3.7 访问网站

```
https://[你的GitHub用户名].github.io/juli-teflon-website/

# 如果首页没显示，直接访问：
https://[你的GitHub用户名].github.io/juli-teflon-website/聚力铁氟龙公司简介.html
```

---

## 四、后续更新流程

修改完文件后，推送更新：

```powershell
cd D:\魏敦鹏\juli-teflon-website

# 如果有新文件或修改
copy "D:\聚力铁氟龙公司网站\聚力铁氟龙公司简介.html" .
copy "D:\聚力铁氟龙公司网站\company_location.html" .

git add .
git commit -m "更新：公司网站内容"
git push
```

---

## 五、常用 GitHub CLI 命令速查

| 命令 | 作用 |
|------|------|
| `gh auth login` | 登录 GitHub |
| `gh auth status` | 查看登录状态 |
| `gh auth logout` | 退出登录 |
| `gh repo clone <owner/repo>` | 克隆仓库 |
| `gh repo view <owner/repo>` | 查看仓库信息 |
| `gh run list` | 查看最近工作流 |
| `gh run watch` | 监控当前工作流 |
| `gh api repos/<owner>/<repo>/pages` | 查看 Pages 状态 |
| `git status` | 查看文件变更状态 |
| `git add .` | 暂存所有变更 |
| `git commit -m "说明"` | 提交变更 |
| `git push` | 推送到 GitHub |
| `git pull` | 拉取最新代码 |

---

## 六、部署方式对比

| 方式 | 难度 | 优点 |
|------|------|------|
| **GitHub Pages** ⭐推荐 | 中等 | 免费、稳定、支持自定义域名 |
| **Netlify** | 简单 | 拖放文件夹即可，自动 HTTPS |
| **Vercel** | 简单 | 自动部署，速度快 |

---

## 七、注意事项

1. **董事长图片**：当前使用本地路径 `file:///C:/...`，部署后需要：
   - 将图片放到 `images/chairman/` 目录
   - 或用图床（如 imgur、sm.ms）

2. **测试清单**：
   - [ ] 电脑浏览器访问
   - [ ] 手机浏览器访问
   - [ ] 平板浏览器访问
   - [ ] 所有导航链接正常
   - [ ] 访客表单可提交
   - [ ] 主题切换正常
   - [ ] 地图导航链接正确

3. **文件编码**：所有 HTML 文件使用 UTF-8 编码，GitHub Pages 默认支持

---

## 八、备用部署（Netlify - 最简单）

如果嫌 GitHub Pages 麻烦，直接去 netlify.com 拖放文件夹就行，不需要 CLI：

1. 访问 https://app.netlify.com/
2. 把 `D:\聚力铁氟龙公司网站` 整个文件夹拖进去
3. 自动生成网址：`xxx.netlify.app`
4. 可以绑定自定义域名

---

> 整理自：`D:\聚力铁氟龙公司网站\` 中的以下文件：
> - `DEPLOYMENT_GUIDE.md`（完整部署指南）
> - `simple_deploy.md`（简易部署步骤）
> - `README.md`（项目说明 + 功能清单）
> - `website_config.json`（网站配置）
> - `一键复制部署代码.html`（交互式部署页面）
> - `手动部署GitHub_Pages.bat` / `自动部署.ps1`（自动部署脚本）
