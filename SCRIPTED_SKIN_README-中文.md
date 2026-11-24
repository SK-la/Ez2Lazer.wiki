# 脚本皮肤文档入口

[中文](./SCRIPTED_SKIN_README-中文) | [English](./SCRIPTED_SKIN_README-English)

## 文档清单

> 脚本皮肤会在游戏进程内以当前用户权限运行，可以读写文件、启动进程和访问网络，**没有沙箱**。只启用你信任的脚本；修改开关后重启游戏生效。

- 系统说明与命名/加载规则（必读）：[**脚本皮肤说明文档**](./SCRIPTED_SKIN_OVERVIEW-中文)

- 接口与关键类 API 参考：[**脚本皮肤 API 文档**](./SCRIPTED_SKIN_API-中文)

- 从零开始的使用步骤和常见问题：[**脚本皮肤使用文档**](./SCRIPTED_SKIN_USAGE-中文)

- Mania Transformer 完整示例（BPM 动画 + 暂停行为）：[**Mania 示例文档**](./SCRIPTED_SKIN_EXAMPLE-ManiaTransformer-中文)

## 示例文件

[`TestScriptedSkin/`](https://github.com/SK-la/Ez2Lazer/tree/master/docs/TestScriptedSkin) 目录包含完整可运行的示例：

- [`TestScriptedSkin.csx`](https://github.com/SK-la/Ez2Lazer/tree/master/docs/TestScriptedSkin/TestScriptedSkin.csx)：主皮肤脚本，展示基本结构和 HUD 自定义
- [`ManiaTestScriptedSkinTransformer.csx`](https://github.com/SK-la/Ez2Lazer/tree/master/docs/TestScriptedSkin/ManiaTestScriptedSkinTransformer.csx)：Mania 专用 transformer
- [`skin.ini`](https://github.com/SK-la/Ez2Lazer/tree/master/docs/TestScriptedSkin/skin.ini)：皮肤配置文件

这些示例是当前最新实践的标准模板，可以直接复制修改使用。

## 快速开始

### 核心概念

当前脚本皮肤的实现方式是**直接继承 `Skin` 类**，而不是实现特殊接口。

### 基本步骤

1. 在 `EzResources/ScriptedSkin/<FolderName>/` 创建目录
2. 创建 `<FolderName>.csx` 主脚本文件
3. 继承 `Skin` 类并提供 `CreateInfo()` 静态方法
4. 在皮肤设置启用脚本皮肤并重启，再选择 `[Script] <目录名>`

### 关键规则

- **根目录**：`EzResources/ScriptedSkin/<FolderName>/`
- **主脚本推荐**：`<FolderName>.csx`
- **Mania 脚本推荐**：`Mania<FolderName>Transformer.csx`
- **兼容旧命名**：`Skin.csx`、`ManiaTransformer.csx`
- **不要写 namespace**：`.csx` 使用全局命名空间
- **必须提供 CreateInfo()**：返回 `SkinInfo` 元数据
- **选择列表标签**为 `[Script] <目录名>`。`CreateInfo()` 在脚本加载时提供皮肤元数据

## 下一步

- 阅读 [**脚本皮肤使用文档**](./SCRIPTED_SKIN_OVERVIEW-中文) 了解系统工作原理
- 查看 [**脚本化皮肤用户指南**](./SCRIPTED_SKIN_USAGE-中文) 开始创建你的第一个脚本皮肤
- 参考 `TestScriptedSkin/` 中的示例代码
