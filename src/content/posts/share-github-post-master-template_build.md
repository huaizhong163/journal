---
share: true
title: 我的第一篇公开笔记
categories:
  - 技术笔记
  - 学习记录
---

> [!abstract] 全流程概览
> 从零搭建一个可以通过手机访问的个人笔记网站，共四步：
> - [ ] **第一步**：用模板创建仓库
> - [ ] **第二步**：生成 GitHub 访问令牌
> - [ ] **第三步**：在 Obsidian 中配置 Post Master
> - [ ] **第四步**：部署到 Cloudflare Pages

---

## 🎯 第一步：基于模板创建仓库

1. **搜索仓库**：进入 [`weichen-ink/post-master-template`](https://github.com/weichen-ink/post-master-template)
2. **使用模板**：点击仓库页面右上角绿色 **Use this template** → **Create a new repository**
3. **创建仓库**：为你的网站仓库起个名字（例如 `journal`），其他选项保持默认，点击底部 **Create repository**

> [!tip] 命名建议
> 仓库名尽量简短好记，它会出现在后续的配置项和网址中。

---

## 🔑 第二步：生成 GitHub 访问令牌（Token）

> [!info] 这个令牌是什么
> 它是让 Obsidian 能安全地往你的仓库里写笔记的「钥匙」。

1. 登录 GitHub，点击右上角头像 → **Settings**
2. 左侧菜单最下方 → **Developer settings**
3. **Personal access tokens** → **Fine-grained tokens** → **Generate new token**

### 配置令牌

| 配置项                   | 填写内容                                                        |
| --------------------- | ----------------------------------------------------------- |
| **Token name**        | `obsidian-journal`                                          |
| **Expiration**        | 90 天（可自选）                                                   |
| **Repository access** | Only select repositories → 只勾选你刚创建的网站仓库                     |
| **Permissions**       | Repository permissions → **Contents** 设为 **Read and write** |

4. 点击 **Generate token**

> [!danger] 令牌只显示一次
> 生成后请**立即复制并妥善保存**，页面刷新后就再也看不到了。
> 建议存进密码管理器，**不要直接写在笔记里**。

---

## ⚙️ 第三步：在 Obsidian 中配置 Post Master

打开 Post Master 的设置界面，填入以下信息：

| 设置项 | 填写内容 |
| --- | --- |
| **仓库所有者** | `huaizhong163` |
| **仓库名称** | 你刚创建的仓库名（如 `journal`） |
| **发布分支** | `main` |
| **模板子目录** | 留空 |
| **GitHub 访问令牌** | 粘贴第二步生成的 Token（以 `github_pat_` 开头） |

填好后点击 **测试**，提示连接成功即表示配置正确。

---

## 🚀 第四步：部署网站

> [!note] 为什么需要部署
> 仓库创建好后，还需要部署到免费的托管平台，网站才能通过公开网址被手机访问。

### 一、Cloudflare Pages 部署

- 登录地址：<https://dash.cloudflare.com/login>
- 使用 **Cloudflare 访问 GitHub 账户** 登录

#### 1. 选择仓库访问范围（关键）

在 "for these repositories" 下有两个选择：

| 选项 | 说明 | 适用场景 |
| --- | --- | --- |
| **All repositories**（推荐） | 授权 Cloudflare 访问账户下的**所有仓库** | 个人使用最省事，日后新建笔记库也能自动连接 |
| **Only select repositories** | 只授权**特定仓库**（如只勾选 `journal`） | 希望严格限制 Cloudflare 的访问范围 |

> [!tip] 建议
> 直接选 **All repositories** 即可，这是个人项目最顺畅的路径，Cloudflare 官方也支持这两种方式。

#### 2. 点击安装授权按钮

选好范围后，点击下方绿色的 **Install & Authorize** 按钮。页面下方的小字会引导你跳转到 `https://dash.cloudflare.com/pages/installations/github`，这是正常流程，点击按钮即可。

#### 3. 选择旧版 Pages 入口

在页面中找到并点击 **Continue to Pages** 或 **Get started** 链接（位于 `Workers` 设置下方的小字链接）。

> [!note]
> Cloudflare 现在把 Pages 入口折叠得比较深，这是专门用于静态网站、Git 仓库自动部署的传统工作流。

#### 4. 选择 GitHub 仓库

进入 Pages 界面后 → **Import an existing Git repository** → 选择 **GitHub** → 选中 `huaizhong163/journal` 仓库

#### 5. 填写配置参数

| 配置项 | 填写内容 |
| --- | --- |
| **Production branch** | `main` |
| **Framework preset** | `None` |
| **Build command** | `pnpm build` |
| **Build output directory** | `dist` |
| **Root directory** | 留空（仓库根目录即项目根目录时） |

#### 6. 保存并部署

点击 **Save and Deploy**，等待构建完成即可获得 `*.pages.dev` 网址。

### 二、补充提醒

> [!warning] 隐私提醒：把仓库转为 Private
> 现在网站跑通后，可在 GitHub 仓库的 **Settings → General → Danger Zone → Change repository visibility** 中把它改为 **Private**，保护笔记历史和源码。
> Cloudflare Pages 对私有仓库同样支持自动构建；改完后在 Cloudflare 重新触发一次部署确认正常即可。

> [!warning] `.pages.dev` 链接本身是公开的
> 即使仓库私有，`journal-9uh.pages.dev` 这个网址任何知道的人都能访问。
> 如果只想自己手机看，把网址收藏好、不对外分享即可；未来若需要访问控制，可再考虑 **Cloudflare Access** 或**自定义域名**方案。

> [!tip] 免费额度完全够用
> Pages 免费版每月提供 **500 次构建**、**无限带宽**，每个站点最多 **20,000 个文件**，单文件最大 **25 MiB**，对个人笔记站绰绰有余。

> [!success] 后续自动部署
> 部署成功后，每次通过 Post Master 发布笔记并推送到 GitHub，Pages 都会自动检测更新并重新构建，无需手动操作。

---

## 🔗 参考链接

- 模板仓库：<https://github.com/weichen-ink/post-master-template>
- Post Master 插件说明：<https://www.obsidianstats.com/plugins/post-master>
- Cloudflare 控制台：<https://dash.cloudflare.com/login>