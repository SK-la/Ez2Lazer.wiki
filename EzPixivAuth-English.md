# EzPixivAuth (Pixiv refresh_token tool)

[中文](./EzPixivAuth-中文) | [English](./EzPixivAuth-English)

[← Pixiv Menu Background](./Pixiv-Menu-Background-English)

> **Purpose**: Low-code OAuth login for Ez2Lazer **Pixiv follow feed** menu backgrounds, to obtain a `refresh_token`.  
> **Standalone repo**: [github.com/SK-la/EzPixivAuth](https://github.com/SK-la/EzPixivAuth) (auditable source, not bundled in the main `osu` build)  
> **Recommended version**: [v1.0.3+](https://github.com/SK-la/EzPixivAuth/releases/tag/v1.0.3) (fixes garbled script text on localized Windows)  
> **In-game**: Main menu → Settings → Background source Pixiv → **Check login**; use **Enter manually** only when you already have a token (password field, hidden by default).

---

## Steps

1. Open [EzPixivAuth Releases](https://github.com/SK-la/EzPixivAuth/releases) and download `EzPixivAuth-win-x64.zip`.
2. Extract to any folder.
3. **Double-click `GetPixivRefreshToken.bat`** (no command line needed).
4. Sign in to Pixiv in the WebView2 window.
5. The tool will:
   - Write **`pixiv_auth.json`** directly to the **Ez2Lazer data directory** (same folder as `client.realm`; default `%AppData%\osu-Ez2Lazer`, custom path from `storage.ini` `FullPath`, portable build uses the install directory when Ez2osu! is running; falls back to **Desktop** if not found);
   - **Open** that folder automatically;
   - Remind you: **do not share pixiv_auth.json** (equivalent to account credentials).
6. Restart or reopen Ez2Lazer, select Pixiv as the background source, then click **Check login**.

---

## Requirements

- Windows 10 / 11
- [.NET 8 Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) (same as Ez2Lazer)
- [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) (usually preinstalled with Edge)

---

## How it works

| Component | Role |
|-----------|------|
| `GetPixivRefreshToken.bat` | User entry point |
| `GetPixivRefreshToken.ps1` | PKCE, token exchange, result display |
| `PixivOAuthLogin.exe` | WebView2 window, Pixiv Android UA, intercepts OAuth `code` |

Credentials use the same public Android client `client_id` as [`PixivConstants`](https://github.com/SK-la/osu/blob/master/osu.Game/EzOsuGame/Background/Pixiv/PixivConstants.cs) in Ez2Lazer, for local background fetch only; nothing is uploaded to osu! servers.

---

## Relation to EzRealmSync

Both are **Ez2Lazer sidecar tools** with separate repos and releases:

| Tool | Purpose |
|------|---------|
| [EzRealmSync](./EzRealmSyncTool-中文) (中文) | Maintain `client.realm` |
| **EzPixivAuth** | Obtain Pixiv `refresh_token` |
