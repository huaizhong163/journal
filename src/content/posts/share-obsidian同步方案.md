---
share: true
title: Obsidian 免费跨平台同步方案
created: 2026-12-23
updated: 2026-12-23
categories:
  - 技术笔记
  - 同步方案
related:
  - "[[share-github-post-master-template_build]]"
  - "[[github-post-master-template_build]]"
---

> [!abstract] 方案速览
> 本文整理三种**免费**的 Obsidian 多端同步方案：
> - **方案一**：Remotely Save / WebDAV Sync + Koofr / 坚果云（最省心）
> - **方案二**：Obsidian Git + GitHub 私有仓库（电脑端最佳，手机端偏折腾）
> - **方案三**：Syncthing P2P 直连（隐私最好，iOS 有硬伤）

---

## 🧭 怎么选：一张表看清楚

| 你的情况                         | 推荐方案                                                  |
| ---------------------------- | ----------------------------------------------------- |
| **电脑 + 手机（含 iPhone），想省心**    | **Remotely Save / WebDAV Sync + Koofr / 坚果云**         |
| **主要是电脑与电脑同步**，手机偶尔只读查看      | WebDAV 同步手机端设为「仅接收」；或电脑用 obsidian-git + 手机 GitSync 应急 |
| **极度看重隐私**，愿意折腾，且手机是 Android | **Syncthing**                                         |
| **需要完整版本历史**，不介意手机端操作繁琐      | obsidian-git（电脑）+ GitSync（手机）                         |

> [!tip] 务实建议
> 既然已经配置了 GitHub Token 和仓库，最顺手的起点是 **WebDAV 同步方案**，它不要求改变现有的 GitHub 发布流程：
> - 发布网站 → 走 Post Master
> - 多端同步 → 走 WebDAV
> 两者可以并存、互不干扰。确认同步稳定后，如果还想要 Git 版本历史，再在电脑端叠加 obsidian-git 也不迟。

---

## ☁️ 方案一：WebDAV 同步（最推荐给普通用户）

>[!warning] 注意：已经使用

核心思路：用社区插件把笔记库同步到免费的 WebDAV 存储上。常用的插件是 **Remotely Save**，也可以使用 **WebDAV Sync**（对速率限制更稳）。

### 配置流程

- [ ] **1. 准备免费的 WebDAV 存储**

| 服务 | 免费空间 | WebDAV 地址 | 说明 |
| --- | --- | --- | --- |
| **Koofr**（国外） | 10 GB | `https://app.koofr.net/dav/Koofr` | 在设置中生成**应用密码** |
| **坚果云**（国内） | 纯文本够用 | `https://dav.jianguoyun.com/dav/` | 网页端「账户信息 → 安全选项 → 添加应用」生成**应用密码**，不要用登录密码 |

- [ ] **2. 安装同步插件**
  1. 打开 Obsidian → **设置 → 第三方插件**
  2. 关闭安全模式 → 搜索插件（`Remotely Save` 或 `WebDAV Sync`）
  3. 安装并启用

- [ ] **3. 在每台设备填入相同的 WebDAV 信息**
  - 远程服务类型：**WebDAV**
  - 填入：**服务器地址、用户名、应用密码**
  - 建议设置「远程基础目录」，如 `/journal/` 或 `/obsidian/`，避免与其他文件混在一起

- [ ] **4. 设置同步策略**
  - 电脑端：开启自动同步 / 保存时同步
  - 手机端：如果不想两端同时修改造成冲突，可设为**仅接收**——电脑负责双向同步，手机只拉取不推送，从机制上消灭冲突

##  个人配置记录（已经使用的两种途径）

### koofr同步设置

> [!warning] 请勿在笔记中保存明文密码
> 真实凭证请存放在密码管理器中，此处仅保留占位符。

- **服务器地址**：`https://app.koofr.net/dav/Koofr`
- **账号**：`huaizhong_xu@163.com`
- **凭证**：`【请填入你新生成的 Koofr 应用密码】`

**排除规则截图：**

| webdav-sync插件设置                                     | sync-engine插件设置                                         |
| --------------------------------------------------- | ------------------------------------------------------- |
| ![[../attachments/Pasted image 20261223154918.png]] | ![](../attachments/Pasted%20image%2020261224095541.png) |

### 坚果云同步设置

**坚果云设置**：用时待定

> [!note] 优点与注意
> - **优点**：不涉及 Git 命令，手机端体验稳定，Koofr 的 10GB 空间足够存大量 Markdown 和少量附件。
> - **注意**：坚果云免费账户 WebDAV 有频率限制（约每 30 分钟 600 次请求），同步间隔不要设得过短。
> - **隐私**：数据经过第三方存储，**不要放密码、密钥等敏感信息**。

- **登陆方式：** 手动
- **账号**：`huaizhong_xu@163.com`
- **凭证**：`【请填入你在电脑客户端创建生成的应用密码】`

| 过滤规则：底部新加了几个不需要同步的文件夹 | ![](../attachments/Pasted%20image%2020261224100240.png) |
| --------------------- | ------------------------------------------------------- |

---

## 🌿 方案二：Obsidian Git + GitHub 私有仓库

>[!warning] 注意：本人尚未使用

适合技术用户；**电脑与电脑之间**非常干净，用 `obsidian-git` 把整个 vault 提交到私有仓库，利用 Git 做版本管理和双向同步。

### 核心配置（电脑端）

- 在 GitHub 创建**私有仓库**作为笔记库远端。
- 在 vault 根目录创建 `.gitignore`，排除本地状态文件：
  - `.obsidian/workspace.json`
  - `.obsidian/workspace-mobile.json`
  - 否则每次切换设备几乎必然触发合并冲突。
- 创建 `.gitattributes`，统一换行符为 `LF`，避免 Windows 与 macOS 之间整篇笔记变成“幽灵差异”。
- 在 obsidian-git 设置中开启：
  - `autoPullOnBoot`（启动时自动拉取）
  - `pullBeforePush`（推送前先拉取）

### 手机端的重要限制

> [!warning] 手机端不省心
> `obsidian-git` 官方明确表示移动端 Git 实现**非常不稳定**，不建议在手机上直接用这个插件。
> 替代方案：
> - **GitSync**（Android / iOS 均有）
> - Android 用 **MGit** 配合手动 pull / commit / push
> 但手机端操作成本明显高于 WebDAV 插件。

### 优缺点对比

| 优点 | 缺点 |
| --- | --- |
| 完全免费 | 手机端不省心 |
| 版本历史永久保留 | iOS 需要借助 Working Copy 等外部应用 |
| 电脑端体验极佳 | 不适合“手机上随手记一笔” |
| 数据完全自主（私有仓库） | 配置门槛高于 WebDAV |

---

## 🔄 方案三：Syncthing（P2P 直连）

>[!warning] 注意：本人尚未使用

开源点对点同步工具，笔记数据**不经过任何第三方云**，直接在设备之间加密传输。

### 核心流程

- [ ] 在电脑和 Android 手机安装 Syncthing
- [ ] 把 Obsidian vault 所在文件夹添加为共享文件夹
- [ ] 在手机 Syncthing 的「设备」页添加电脑设备 ID，完成配对并接受文件夹共享
- [ ] 在 `.stignore` 文件中排除不需要同步的缓存或临时文件，减少冲突

### 优缺点对比

| 优点              | 硬伤                                           |
| --------------- | -------------------------------------------- |
| 完全免费、无广告、无第三方云  | **iOS/iPadOS 没有官方客户端**，需用 Möbius Sync 等第三方应用 |
| 隐私性在免费方案中最好     | iOS 第三方封装配置复杂、稳定性不如 Android                  |
| Android 端体验相对可靠 | 要求设备**至少一端在线**才能同步，不像云方案那样“随时可推可拉”           |

---

## 📚 参考来源

- XDA：<https://www.xda-developers.com/how-to-sync-notes-on-obsidian-for-free-across-all-devices/>
- CSDN / 掘金 / PHP中文网相关 Obsidian WebDAV 配置文章
- obsidian-git 官方文档：<https://docsearch.algolia.com/mcp/docs/repo/vinzent03/obsidian-git>
- Syncthing 相关教程（百度云社区、SkillHub 等）