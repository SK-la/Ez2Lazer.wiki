# HitResultScore Tables (中文)

[中文](./HitResultScore-Tables-中文) | [English](./HitResultScore-Tables-English)

## 说明
EzHUDHitResultScore 组件专用。

此表格展示了不同游戏模式下 `HitResult` 枚举值到资源文件夹名称的映射关系。

资源文件夹名称模板：`GameTheme/{theme}/judgement/{resultName}`
- `{theme}`: 是文件夹名称，内置列表，不能增加。
- `{resultName}`: 在游戏内自定义模版名称，支持下级目录、带自定义后缀的动态帧。默认是 `{resultName}/frame_{0}.png`


## 映射表格

| HitMode             | Perfect | Great | Good | Ok | Meh  | Miss | Poor |
|---------------------|---------|-------|------|----|------|------|------|
| Lazer/Classic       | Kool    | Cool  | Good | Ok | Bad  | Miss | -    |
| EZ2AC               | Kool    | Cool  | Good | -  | Miss | Fail | -    |
| O2Jam               | Cool    | -     | Good | -  | Bad  | Miss | -    |
| BMS (IIDX/LR2/Raja) | Kool    | Cool  | Good | -  | Miss | Fail | Poor |
| Malody (E/B)        | Kool    | Cool  | Good | -  | Miss | Miss | -    |

> **优先级:** Bad > Miss > Fail > Poor, 当这四个判定找不到某个资源时，会按这个优先级列队前移


## 图片缺失时处理
- Bad找不到时，使用Miss, Miss使用Fail, Fail依然使用Fail
- Miss找不到时, 使用Fail
- Fail找不到时，跳过显示
- Poor找不到时，使用Fail；Poor不会作为替代其他判定的资源使用。


## 注意事项
- 空单元格表示该模式下不支持对应的 HitResult 类型
- 某些模式会将多个 HitResult 映射到同一个资源名称