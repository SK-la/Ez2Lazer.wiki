# 脚本皮肤说明文档 -中文

本文描述当前分支里脚本皮肤功能的实际行为（以代码为准）。

## 1. 目标

脚本皮肤允许通过 `.csx` C# 脚本文件自定义游戏皮肤，放置在 `EzResources/ScriptedSkin/` 目录下，游戏内自动发现并加载。同一目录可同时放置与传统皮肤相同的 `skin.ini`、图层 `*.json` 与素材文件。

**核心特点：**
- 直接继承 `Skin` 类，无需实现特殊接口
- 支持热重载，修改脚本后自动生效
- 可与传统皮肤资源（贴图、音效、配置文件）混合使用
- 支持 Mania 模式专用 transformer

## 2. 目录结构与命名规则

### 推荐结构

```
EzResources/
└── ScriptedSkin/
    └── MySkin/
        ├── MySkin.csx                          # 主脚本（推荐命名：<SkinName>.csx）
        ├── ManiaMySkinTransformer.csx          # Mania 扩展（可选，推荐命名：Mania<SkinName>Transformer.csx）
        ├── skin.ini                            # 皮肤配置（可选）
        └── MainHUDComponents.json              # HUD 布局（可选）
```

### 命名规则

**主脚本：**
- **推荐**：`<SkinName>.csx`（例如 `MySkin.csx`）
- **兼容旧命名**：`Skin.csx`
- 其他 `.csx` 文件（排除 `*Transformer.csx`）也会被识别

**Mania Transformer：**
- **推荐**：`Mania<SkinName>Transformer.csx`（例如 `ManiaMySkinTransformer.csx`）
- **兼容旧命名**：`ManiaTransformer.csx`

### 脚本约定

- **不要写 `namespace`**：`.csx` 脚本应使用全局命名空间
- **必须提供 `CreateInfo()` 静态方法**：返回 `SkinInfo` 对象
- **构造函数签名**：必须有 `(SkinInfo, IStorageResourceProvider, IResourceStore<byte[]>)` 构造函数

## 3. 发现与加载流程

对应实现：`osu.Game/Skinning/SkinManager.cs`

### 扫描阶段

1. 扫描 `EzResources/ScriptedSkin/*` 子目录
2. 每个子目录寻找主脚本（优先级从高到低）：
   - `<DirectoryName>.csx`（按目录名匹配的脚本）
   - `*Skin.csx`（按文件名排序取第一个）
   - `Skin.csx`
   - 其他 `.csx`（排除 `*Transformer.csx`）
3. 读取脚本元数据：
   - 优先调用 `CreateInfo()` 静态方法
   - 其次通过类型反射推断
4. 生成虚拟 `SkinInfo`：
   - `ID`：按目录名稳定生成（MD5 哈希）
   - `Hash`：保存目录名用于路径反查
   - `InstantiationInfo`：指向 `Skin` 子类类型

### 加载阶段

5. 在皮肤选择列表显示，名称格式：`[Script] {Name} {Creator}`
6. 用户选择时：
   - 用 Roslyn 编译 `.csx` 脚本
   - 通过反射实例化 `Skin` 子类
   - 自动注入脚本目录的 fallback resource store
7. 加载同目录的资源文件：
   - `skin.ini`：解析为 `Configuration`
   - `{GlobalSkinnableContainers}.json`：如 `MainHUDComponents.json`
   - 贴图、音效等素材文件

## 4. 游戏内显示名规则

对应实现：`osu.Game/Skinning/SkinInfo.cs`

脚本皮肤显示名固定模板：

```
[Script] {Name} {Creator}
```

其中：

- 仅脚本皮肤使用该模板
- `Name`、`Creator` 来自脚本的 `CreateInfo()` 返回的 `SkinInfo`
- `Creator` 为空时自动 `TrimEnd()`，不会残留尾部空格
- 示例：`[Script] MySkin AuthorName` 或 `[Script] MySkin`（无作者时）

## 5. Protected 保护模式

脚本皮肤可设置 `Protected = true`，行为与内置受保护皮肤一致。

### 设置方式

在 `CreateInfo()` 中设置：

```csharp
public static SkinInfo CreateInfo() => new SkinInfo
{
    Name = "MySkin",
    Creator = "Author",
    Protected = true,  // 启用保护模式
    InstantiationInfo = typeof(MySkin).GetInvariantInstantiationInfo(),
};
```

### 效果

- `Protected = true` 时，编辑器触发修改会先走 `EnsureMutableSkin()` 生成副本
- 不会直接修改原皮肤文件
- 适合分发不可修改的皮肤模板

## 6. Mania Transformer 机制

对应实现：`osu.Game.Rulesets.Mania/Skinning/Scripted/ManiaScriptedSkinTransformer.cs`

### 工作原理

进入 Mania 模式后，系统会在主脚本同目录查找 Mania 专用 transformer：

1. `Mania{MainScriptStem}Transformer.csx`（例如主脚本是 `MySkin.csx`，则找 `ManiaMySkinTransformer.csx`）
2. `ManiaTransformer.csx`

如果找到则创建 transformer 实例，未提供时回退到主皮肤默认行为。

### Transformer 职责

- 继承 `SkinTransformer` 类
- 重写 `GetDrawableComponent` 提供 Mania 专用组件
- 重写 `GetConfig` 提供 Mania 专用配置（如列宽、判定线位置等）
- 未处理的请求委托给 `base` 回退到主皮肤

### 示例场景

- 自定义 Mania 轨道背景
- 调整判定线位置和样式
- 自定义连击计数器、按键反馈等 HUD 元素
- 设置列宽、间距等布局参数

## 7. 热重载机制

对应实现：

- `osu.Game/EzOsuGame/ScriptedSkin/HotReloadManager.cs`
- `osu.Game/EzOsuGame/ScriptedSkin/ScriptFileWatcher.cs`
- `osu.Game/Skinning/SkinManager.cs`

### 自动重载

- 监控 `EzResources/ScriptedSkin/` 下所有 `.csx` 文件变化
- 文件保存后自动触发重载（防抖延迟 500ms）
- 重载失败时在日志中显示错误信息
- 重载成功后立即应用新皮肤，无需重启游戏

### 手动重载

可以通过代码触发：

```csharp
await SkinManager.TriggerScriptReload(scriptPath);
```

### 开发工作流

1. 编辑 `.csx` 文件
2. 保存文件
3. 等待约 0.5 秒自动重载
4. 在游戏中立即看到效果
5. 如有错误，查看 runtime log 修复后重新保存

## 8. 完整示例

参考 `docs/TestScriptedSkin/` 目录：

- `TestScriptedSkin.csx`：主皮肤脚本，展示基本结构和 HUD 自定义
- `ManiaTestScriptedSkinTransformer.csx`：Mania 专用 transformer
- `skin.ini`：皮肤配置文件

这些示例文件是当前最新实践的标准模板，可以直接复制修改使用。
