---
share: true
title: 我的第一篇公开笔记
---
### 🎯 第一步：基于正确模板创建你的仓库

1. 搜索：点击进入 `weichen-ink/post-master-template`[](https://github.com/weichen-ink/post-master-template) 这个仓库。
2. 选择：在仓库页面的右上方，找到并点击绿色的 **“Use this template”** 按钮，然后选择 **“Create a new repository”**。
3. 在创建页面，为你自己的网站仓库起个名字（比如 `journal`），其他选项保持默认即可，最后点击底部的 **“Create repository”** 完成创建。

### 🔑 第二步：生成 GitHub 访问令牌 (Token)

这个令牌是让 Obsidian 能安全地往你的仓库里写笔记的“钥匙”。
1. 登录 GitHub 后，点击右上角头像，进入 **Settings** (设置)。
2. 在左侧菜单最下方，找到 **Developer settings** (开发者设置)。
3. 选择 **Personal access tokens** → **Fine-grained tokens**，然后点击 **Generate new token**。
4. **配置令牌**：
    - **Token name**：起个名字，比如 `obsidian-journal`。
    - **Expiration**：设置一个过期时间（比如 90 天）。
    - **Repository access**：选择 **Only select repositories**，然后在下拉菜单中**只选择你刚才创建的那个网站仓库**（如 `journal-site`）。
    - **Permissions** (权限)：展开 **Repository permissions**，找到 **Contents**，将其权限设置为 **Read and write**。这是发布所必需的。[](https://www.obsidianstats.com/plugins/post-master#1)
5. 点击 **Generate token** 生成令牌。**请立即复制并妥善保存这个令牌**，因为页面刷新后它就再也看不到了。

### ⚙️ 第三步：回到 Obsidian 配置 Post Master

现在回到你截图的那个 Obsidian 设置界面，填入以下信息：

| 设置项             | 填写内容                               |
| --------------- | ---------------------------------- |
| **仓库所有者**       | huaizhong163                       |
| **仓库名称**        | 你刚刚创建的仓库名（journal）                 |
| **发布分支**        | `main`                             |
| **模板子目录**       | 留空                                 |
| **GitHub 访问令牌** | 粘贴第二步生成的 Token（以 `github_pat_` 开头） |
填好后，点击 **“测试”** 按钮。如果提示连接成功，就说明配置正确了。

### 🚀 下一步：部署网站

仓库创建好之后，为了能让网站通过一个公开的网址被手机访问，你还需要将它部署到免费的托管平台上。
根据模板仓库的说明，你可以将刚创建的仓库导入 **Vercel**、**Cloudflare Pages** 或 **GitHub Pages**。以 Vercel 为例，导入仓库后，平台通常会自动识别并配置好，你只需确认构建命令为 `npm run build`，输出目录为 `dist`，Node.js 版本选择 `22.12+` 即可。[](https://github.com/weichen-ink/post-master-template)
部署完成后，Vercel 会给你一个专属的网址。之后，你在 Obsidian 里通过 Post Master 发布笔记，网站就会自动更新，你在手机上打开这个网址就能看到了。