# EzPixivAuth（Pixiv refresh_token 工具）

> **产品定位**：为 Ez2Lazer「Pixiv 关注流」主菜单背景提供 **低代码** OAuth 登录，换取 `refresh_token`。  
> **独立仓库**：[github.com/SK-la/EzPixivAuth](https://github.com/SK-la/EzPixivAuth)（源码可审计，不编入 `osu` 主程序）  
> **游戏内**：主菜单设置 → 背景源选 Pixiv → 粘贴 token 并保存。

---

## 使用步骤

1. 打开 [EzPixivAuth Releases](https://github.com/SK-la/EzPixivAuth/releases)，下载 `EzPixivAuth-win-x64.zip`。
2. 解压到任意文件夹。
3. **双击 `GetPixivRefreshToken.bat`**（无需打开命令行）。
4. 在弹出的 WebView2 窗口内完成 Pixiv 登录。
5. 工具会：
   - 在弹窗与控制台显示 `refresh_token`（并复制到剪贴板）；
   - 将 `pixiv_auth.json.template` 写到 **Ez2Lazer 数据目录**（与 `client.realm` 同目录；默认配置在 `%AppData%\osu-Ez2Lazer`，自定义路径读该目录下 `storage.ini` 的 `FullPath`；便携版在 Ez2osu! 运行时取安装目录），找不到时写到 **桌面**；
   - **自动打开**该文件所在文件夹；
   - 提醒：**勿将 token / json 发给他人**（等同于账号密钥）。
6. 在 Ez2Lazer 中粘贴 token 并「保存」，或将 template 重命名为 `pixiv_auth.json` 放到数据目录。

---

## 系统要求

- Windows 10 / 11
- [.NET 8 Runtime](https://dotnet.microsoft.com/download/dotnet/8.0)（与 Ez2Lazer 相同）
- [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)（多数机器已随 Edge 安装）

---

## 原理简述

| 组件 | 作用 |
|------|------|
| `GetPixivRefreshToken.bat` | 用户唯一入口 |
| `GetPixivRefreshToken.ps1` | PKCE、换 token、展示结果 |
| `PixivOAuthLogin.exe` | WebView2 窗体，伪装 Pixiv Android UA 拦截 OAuth `code` |

凭证与 Ez2Lazer 内 [`PixivConstants`](https://github.com/SK-la/osu/blob/master/osu.Game/EzOsuGame/Background/Pixiv/PixivConstants.cs) 使用同一公开 Android 客户端 `client_id`，仅用于本机背景拉取，不上传服务器。

---

## 与 EzRealmSync 的关系

二者均为 **Ez2Lazer 侧车工具**，独立仓库、独立发布：

| 工具 | 用途 |
|------|------|
| [EzRealmSync](EzRealmSyncTool-中文.md) | 维护 `client.realm` |
| **EzPixivAuth** | 获取 Pixiv `refresh_token` |
