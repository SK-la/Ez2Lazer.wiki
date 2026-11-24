# Ez2Lazer Wiki

这里的功能会不定期更新，但不一定是最新的。

## 快速导航

- [功能总览](./@feature-overview)
- [安装指南（中文）](./@installation)
- [FAQ](./@faq)
- [选歌界面](./@song-select)
- [游戏设置](./@game-settings)
  - [本地账户](./@local-profile)
  - [试验功能](./@experimental)
  - [Pixiv 主菜单背景](./@pixiv-menu-background)
    - [EzPixivAuth 登录工具](./@ezpixivauth)
- [Mod 系统](./@mod)
  - [LA Mod](./@la-mod)
  - [Community Mod](./@community-mod)
- [Skin 系统](./@skin)
  - [Ez 皮肤编辑器](./@skin-editor)
  - [脚本皮肤](./@scripted-skin)
    - [说明文档](./@scripted-skin-overview)
    - [API 文档](./@scripted-skin-api)
    - [使用文档](./@scripted-skin-usage)
- [HUD 组件](./@hud)
- [Mania 技能系统](./@mania-skills)
- [桌宠](./@desktop-pet)
- [谱面编辑器](./@editor)
- [判定与血量](./@judgement-health)
  - [判定与血量参数表](./@hitmode-health-tables)
  - [HitResultScore 分值表](./@hitresult-score-tables)
- [BMS 规则集](./@bms-ruleset)
- [架构概述](./@architecture)
  - [Mania 判定框架](./@mania-judgement-framework)
  - [时间线服务](./@timeline-service)
  - [角逐服务](./@tournament-service)
  - [Ez Client Realm 架构](./@ez-client-realm)

## 维护说明

- 每次发版后，按功能板块更新对应页面，不再在首页堆积 changelog。
- README 仅保留安装入口和文档索引，详细内容以 Wiki 为准。
- 当前代码基线：Ez2Lazer `2026.1122.0-ez2lazer`，已合并上游 `2026.1117.0-lazer`，运行时为 .NET 11 / C# 15，默认启用 net11 Runtime Async；Realm 见 [Ez Client Realm 架构](./@ez-client-realm)（磁盘 `52012`）。
