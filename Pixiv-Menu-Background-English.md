# Pixiv Menu Background (English)

[中文](./Pixiv-主菜单背景-中文) | [English](./Pixiv-Menu-Background-English)

## Background Source and Cache

Ez2Lazer can use illustrations from your **Pixiv follow feed** as the main menu background. On song change, a random cached image from `EzResources/BG_PIXIV` is shown immediately while one new illustration may download in the background. A badge in the lower-left shows the artist and work ID; click it to open the artwork on Pixiv.

Credentials and images are **stored locally only** and are not sent to osu! servers.

---

## Where to configure

1. **Main menu → Settings → Background**
2. Set the background source to **Pixiv follow feed**
3. Use the **Pixiv** section below for login and filters

---

## First-time login

Use the standalone **[EzPixivAuth](./EzPixivAuth-English)** tool (double-click the `.bat` file):

1. Download [EzPixivAuth Releases](https://github.com/SK-la/EzPixivAuth/releases) (**v1.0.3+** recommended for script encoding fixes on localized Windows)
2. Run `GetPixivRefreshToken.bat` and sign in inside the WebView2 window
3. The tool writes **`pixiv_auth.json`** next to `client.realm`
4. In-game, click **Check login**

If you already have a `refresh_token`, expand **Enter refresh_token manually**, paste it, and click **Save**.

---

## Settings

| Setting | Default | Description |
|---------|---------|-------------|
| **Check login / Clear** | — | Verify or delete local `pixiv_auth.json` |
| **Pixiv auto-download** | Off | Keeps prefetching; fetches another feed page when fewer than 10 images are cached |
| **Allow R-18 works** | Off | Filters `sanity_level ≥ 4` or R-18 tags when disabled |
| **Landscape only** | On | Only pages wider than tall; multi-page works pick from landscape pages only |
| **Artist account whitelist** | Empty | When set, only listed `@account` handles are allowed |
| **Artist account blacklist** | Empty | Matching accounts are skipped |
| **Tag include (any)** | Empty | Work must include at least one listed tag |
| **Tag exclude** | Empty | Works with any listed tag are skipped |

**AI-generated works** (Pixiv flags or common AI tags) are filtered when building the follow feed catalog.

Separate list entries with spaces, or commas/semicolons. For tags containing spaces, use commas: e.g. `女の子,AI Generated`.

---

## Behaviour

### Song change

- **Immediate:** random pick from cached `EzResources/BG_PIXIV` (non-blocking)
- **Background:** at most **one** new download per song change when logged in
- Dedup by **illust ID + page**; files are named `{artist}_{illustId}_p{page}.png`

### Cache

- Folder: `EzResources/BG_PIXIV` under the Ez2Lazer data root
- Filters apply when **fetching the follow feed**; only catalog entries are downloaded
- No `.pixiv.json` sidecar files

### Badge

Lower-left label `{user.name}_{illustId}`; click to open Pixiv.

---

## Requirements

- A Pixiv account with followed artists (empty follow feed = no backgrounds)
- Network access to Pixiv APIs (proxy may be required in some regions)
- WebView2 is only required for **EzPixivAuth**, not for in-game backgrounds

---

## Troubleshooting

| Issue | Suggestion |
|-------|------------|
| **Check login** fails | Re-run [EzPixivAuth](./EzPixivAuth-English); ensure `pixiv_auth.json` is next to `client.realm` |
| Blank background | Confirm Pixiv source is selected; follow feed may be empty; enable **auto-download** or change songs to trigger downloads |
| Passkey login unavailable | Use **email + password** in EzPixivAuth |
| Garbled script text | Upgrade EzPixivAuth to **v1.0.3+** |
| Error 918 / invalid OAuth client | Use the latest [EzPixivAuth release](https://github.com/SK-la/EzPixivAuth/releases) |

---

## See also

- [EzPixivAuth tool](./EzPixivAuth-English)
- [Game Settings](./Game-Settings-English)
- Source: [osu.Game/EzOsuGame/Background/Pixiv](https://github.com/SK-la/osu/tree/master/osu.Game/EzOsuGame/Background/Pixiv)
