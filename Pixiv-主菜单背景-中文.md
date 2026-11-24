# Pixiv 主菜单背景（中文）

[中文](./Pixiv-主菜单背景-中文) | [English](./Pixiv-Menu-Background-English)

## 背景来源与缓存

Ez2Lazer 支持将 **Pixiv 关注流** 中的插画用作主菜单背景。切歌时会从本机缓存 `EzResources/BG_PIXIV` 随机选图显示，并在后台从关注流追加下载新图；左下角显示画师与作品 ID 角标，点击可在浏览器打开 Pixiv 作品页。

凭证与图片 **仅保存在本机**，不上传 osu! 服务器。

---

## 使用入口

1. **主菜单 → 设置 → 背景**（或等价背景源设置）
2. 背景源选择 **Pixiv 关注流**
3. 展开下方 **Pixiv** 分区完成登录与过滤配置

---

## 首次登录

推荐使用独立工具 **[EzPixivAuth](./EzPixivAuth-中文)**（低代码，双击 bat 即可）：

1. 下载 [EzPixivAuth Releases](https://github.com/SK-la/EzPixivAuth/releases)（建议 **v1.0.3+**，修复中文 Windows 脚本乱码）
2. 双击 `GetPixivRefreshToken.bat`，在 WebView2 窗口内登录 Pixiv
3. 工具写入 **`pixiv_auth.json`** 到 Ez2Lazer 数据目录（与 `client.realm` 同目录）
4. 回到游戏，点 **检查登录**

若已从其他途径获得 `refresh_token`，可展开 **手动输入 refresh_token** 粘贴后点 **保存**（输入框为隐藏显示，勿泄露）。

---

## 设置项说明

| 设置 | 默认 | 说明 |
|------|------|------|
| **检查登录 / 清除** | — | 验证或删除本机 `pixiv_auth.json` |
| **Pixiv 自动下载** | 关 | 开启后持续预缓存；缓存不足 10 张时自动再拉一页关注流 |
| **允许 R-18 作品** | 关 | 关闭时过滤 `sanity_level ≥ 4` 或含 R-18 标签的作品 |
| **仅横图** | 开 | 只接受宽大于高的页面；多页作品仅在横页中随机 |
| **画师 account 白名单** | 空 | 非空时仅允许列表中的 `@account`；空格分隔，可用逗号/分号 |
| **画师 account 黑名单** | 空 | 命中则跳过 |
| **标签包含（任一）** | 空 | 须至少包含其中一个标签（不区分大小写） |
| **标签排除** | 空 | 命中任一标签则跳过 |

此外，**AI 生成作品**（Pixiv 标记或常见 AI 标签）会在拉取关注流时被过滤，无需单独开关。

列表语法与 osu 标签类似；含空格的标签请用逗号括起，例如：`女の子,AI Generated`。

---

## 行为说明

### 切歌换背景

- **同步**：从 `EzResources/BG_PIXIV` 已有图片中随机选一张，**不阻塞**主菜单
- **后台**：每次切歌最多追加下载 **1** 张（需已登录且关注流 catalog 有未缓存条目）
- 去重按 **作品 ID + 页码**；文件名形如 `{画师名}_{作品ID}_p{页}.png`

### 本地缓存

- 目录：`EzResources/BG_PIXIV`（相对 Ez2Lazer 数据根目录）
- 过滤规则在 **拉取关注流** 时生效；进入 catalog 的条目才会被下载
- 不再写入 `.pixiv.json` 侧车文件

### 角标

主菜单背景左下角显示 `{user.name}_{illustId}`，点击打开 Pixiv 作品页。

---

## 系统要求

- 已登录 Pixiv 账号（需有关注画师，关注流才有内容）
- 网络可访问 Pixiv API（国内环境可能需要系统代理）
- WebView2 仅 **EzPixivAuth 登录工具** 需要；游戏内背景功能本身不依赖 WebView2

---

## 故障排除

| 现象 | 建议 |
|------|------|
| **检查登录** 失败 | 重新运行 [EzPixivAuth](./EzPixivAuth-中文)；确认 `pixiv_auth.json` 与 `client.realm` 同目录 |
| 背景一直空白 | 确认已切到 Pixiv 背景源；关注流是否为空；可开启 **Pixiv 自动下载** 或手动切歌触发后台下载 |
| 通行密钥无法登录 | EzPixivAuth 内请改用 **邮箱 + 密码**（WebView 不支持通行密钥） |
| 脚本中文乱码 | 升级 EzPixivAuth 至 **v1.0.3+** |
| 错误 918 / invalid OAuth client | 使用最新 [EzPixivAuth Release](https://github.com/SK-la/EzPixivAuth/releases) |

---

## 相关链接

- [EzPixivAuth 登录工具](./EzPixivAuth-中文)
- [游戏设置](./游戏设置-中文)
- 源码：[osu.Game/EzOsuGame/Background/Pixiv](https://github.com/SK-la/osu/tree/master/osu.Game/EzOsuGame/Background/Pixiv)
