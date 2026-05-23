# 脚本皮肤使用文档

本页是当前版本的实际使用流程，基于最新实现（直接继承 `Skin` 类）。

## 1. 快速开始

### 第一步：创建目录

在游戏根目录下创建：

```
EzResources/
└── ScriptedSkin/
    └── MySkin/          # 你的皮肤名称
```

### 第二步：创建主脚本文件

在 `MySkin/` 目录中创建 `MySkin.csx`：

```csharp
using JetBrains.Annotations;
using osu.Framework.Audio.Sample;
using osu.Framework.Bindables;
using osu.Framework.Graphics;
using osu.Framework.Graphics.Textures;
using osu.Game.Audio;
using osu.Game.Extensions;
using osu.Game.IO;
using osuTK;
using osuTK.Graphics;

public class MySkin : Skin
{
    public static SkinInfo CreateInfo() => new SkinInfo
    {
        Name = "MySkin",
        Creator = "Your Name",
        Protected = false,
        InstantiationInfo = typeof(MySkin).GetInvariantInstantiationInfo(),
    };

    protected readonly IStorageResourceProvider Resources;

    public MySkin(IStorageResourceProvider resources)
        : this(CreateInfo(), resources)
    {
    }

    [UsedImplicitly(ImplicitUseKindFlags.InstantiatedWithFixedConstructorSignature)]
    public MySkin(SkinInfo skin, IStorageResourceProvider resources, IResourceStore<byte[]>? fallbackStore = null)
        : base(skin, resources, fallbackStore)
    {
        Resources = resources;
    }

    public override Texture? GetTexture(string componentName, WrapMode wrapModeS, WrapMode wrapModeT) 
        => Textures?.Get(componentName, wrapModeS, wrapModeT);

    public override ISample GetSample(ISampleInfo sampleInfo)
    {
        // 返回自定义样本或虚拟样本
        string lookup = sampleInfo.LookupNames.FirstOrDefault() ?? "virtual";
        return new SampleVirtual(lookup);
    }

    public override Drawable? GetDrawableComponent(ISkinComponentLookup lookup)
    {
        // 在这里自定义 HUD 元素
        return base.GetDrawableComponent(lookup);
    }

    public override IBindable<TValue>? GetConfig<TLookup, TValue>(TLookup lookup)
    {
        // 在这里自定义配置
        return base.GetConfig<TLookup, TValue>(lookup);
    }
}
```

**注意：**
- 不要写 `namespace`
- 必须提供 `CreateInfo()` 静态方法
- 必须有带 `[UsedImplicitly]` 属性的构造函数

### 第三步：（可选）添加 skin.ini

在 `MySkin/` 目录中创建 `skin.ini`：

```ini
[General]
Name: MySkin
Author: Your Name
Version: latest

[Colours]
Combo1: 255,192,0
Combo2: 0,202,0
Combo3: 18,124,255
Combo4: 242,24,57
```

### 第四步：启动并选择皮肤

1. 启动游戏
2. 打开皮肤选择菜单
3. 找到并选择 `[Script] MySkin Your Name`
4. 进入游戏即可看到效果

## 2. 资源文件管理

脚本目录即皮肤根目录，可与普通皮肤一样放置资源文件：

### skin.ini

由 `Skin` 基类自动解析为 `Configuration`，支持：
- `[General]`：基本信息（Name、Author、Version）
- `[Colours]`：颜色配置（Combo1-4、MenuGlow 等）
- `[Fonts]`：字体配置
- 其他标准皮肤配置项

### JSON 布局文件

- `{GlobalSkinnableContainers}.json`：例如 `MainHUDComponents.json`
- 定义 HUD 元素的默认布局和位置
- 格式与传统皮肤一致

### 素材文件

- 贴图：`.png`、`.jpg` 等
- 音效：`.wav`、`.mp3` 等
- 字体：`.ttf`、`.otf` 等

在脚本中通过 `Textures?.Get("filename")` 等方式引用。

### 构造函数注入

主脚本构造函数会自动接收脚本目录的 fallback store：

```csharp
public MySkin(SkinInfo skin, IStorageResourceProvider resources, IResourceStore<byte[]>? fallbackStore = null)
    : base(skin, resources, fallbackStore)
{
}
```

无需手动处理资源加载路径。

## 3. 文件命名建议

### 主脚本

- **推荐**：`<SkinName>.csx`（例如 `MySkin.csx`）
- **兼容旧命名**：`Skin.csx`
- 其他 `.csx` 文件（排除 `*Transformer.csx`）也会被识别

### Mania Transformer

- **推荐**：`Mania<SkinName>Transformer.csx`（例如 `ManiaMySkinTransformer.csx`）
- **兼容旧命名**：`ManiaTransformer.csx`

### 查找优先级

系统按以下顺序寻找主脚本：
1. `<DirectoryName>.csx`（与目录名完全匹配）
2. `*Skin.csx`（按文件名排序取第一个）
3. `Skin.csx`
4. 其他 `.csx`（排除 `*Transformer.csx`）

## 4. 如何把现有 C# 皮肤改成脚本

如果你已有 `.cs` 文件的皮肤项目，可以快速转换为脚本皮肤。

### 转换步骤

1. **复制类代码到 `.csx`**
   ```
   Ez2Skin.cs -> MySkin.csx
   ManiaEz2SkinTransformer.cs -> ManiaMySkinTransformer.csx
   ```

2. **删除 `namespace` 声明**
   - 脚本应使用全局命名空间
   - 删除 `namespace MyNamespace { ... }` 包裹

3. **添加 `CreateInfo()` 静态方法**
   ```csharp
   public static SkinInfo CreateInfo() => new SkinInfo
   {
       Name = "MySkin",
       Creator = "Your Name",
       Protected = false,
       InstantiationInfo = typeof(MySkin).GetInvariantInstantiationInfo(),
   };
   ```

4. **确保构造函数签名正确**
   ```csharp
   [UsedImplicitly(ImplicitUseKindFlags.InstantiatedWithFixedConstructorSignature)]
   public MySkin(SkinInfo skin, IStorageResourceProvider resources, IResourceStore<byte[]>? fallbackStore = null)
       : base(skin, resources, fallbackStore)
   {
   }
   ```

5. **添加必要的 using 引用**
   - 根据编译错误补充缺失的命名空间
   - 常用：`JetBrains.Annotations`、`osu.Game.Extensions` 等

6. **测试验证**
   - 启动游戏
   - 选择脚本皮肤
   - 检查显示与行为是否正常

## 5. 显示名与作者信息

脚本皮肤显示模板固定：

```
[Script] {Name} {Creator}
```

### 说明

- `Name`、`Creator` 来自脚本的 `CreateInfo()` 返回的 `SkinInfo`
- `Creator` 为空时不显示尾部空格
- 示例：
  - `Name = "MySkin"`, `Creator = "Author"` → `[Script] MySkin Author`
  - `Name = "MySkin"`, `Creator = ""` → `[Script] MySkin`

### 修改显示名

在 `CreateInfo()` 中修改：

```csharp
public static SkinInfo CreateInfo() => new SkinInfo
{
    Name = "新名称",           // 修改这里
    Creator = "新作者",        // 修改这里
    Protected = false,
    InstantiationInfo = typeof(MySkin).GetInvariantInstantiationInfo(),
};
```

修改后保存文件，等待热重载生效。

## 6. 保护模式（Protected）

若脚本元数据里 `Protected = true`：

- 编辑器修改时会先创建副本
- 不会直接修改原脚本皮肤文件
- 这与内置受保护皮肤的编辑策略一致

### 启用保护模式

```csharp
public static SkinInfo CreateInfo() => new SkinInfo
{
    Name = "MySkin",
    Creator = "Author",
    Protected = true,  // 设为 true 启用保护
    InstantiationInfo = typeof(MySkin).GetInvariantInstantiationInfo(),
};
```

### 适用场景

- 分发不可修改的皮肤模板
- 保护原创皮肤不被随意修改
- 提供稳定的基础皮肤供其他皮肤继承

## 7. 热重载开发工作流

### 自动重载

- 修改 `.csx` 文件并保存后会自动重载
- 监听目录是 `EzResources/ScriptedSkin/`
- 防抖延迟约 500ms（避免频繁保存导致多次重载）

### 开发流程

1. 打开 `.csx` 文件进行编辑
2. 保存文件（Ctrl+S）
3. 等待约 0.5 秒
4. 游戏中立即看到更新效果
5. 如有错误，查看 runtime log 修复后重新保存

### 手动重载

可以通过代码触发手动重载：

```csharp
await SkinManager.TriggerScriptReload(scriptPath);
```

### 调试技巧

- 保持游戏窗口和代码编辑器并排显示
- 修改后立即保存，快速迭代
- 遇到错误时查看日志定位问题
- 可以使用 `Logger.Log()` 输出调试信息

## 8. 常见问题排查

### 看不到皮肤

检查清单：

1. **路径是否正确**
   - 必须在 `EzResources/ScriptedSkin/<目录>/`
   - 目录名可以任意，但要有对应的 `.csx` 文件

2. **是否有可识别的主脚本**
   - 检查文件名是否符合命名规则
   - 确保不是 `*Transformer.csx` 结尾

3. **脚本是否可编译**
   - 查看 runtime log 中的编译错误
   - 常见错误：语法错误、缺少 using、类型不存在

4. **CreateInfo() 是否存在**
   - 必须提供公共静态 `CreateInfo()` 方法
   - 返回有效的 `SkinInfo` 对象

### Mania 扩展不生效

检查文件名：

1. `Mania{MainScriptStem}Transformer.csx`（例如主脚本是 `MySkin.csx`，则找 `ManiaMySkinTransformer.csx`）
2. 或 `ManiaTransformer.csx`

确保：
- Transformer 类继承自 `SkinTransformer`
- 构造函数签名为 `(ISkin skin, IBeatmap beatmap)`
- 重写了需要的方法（`GetDrawableComponent`、`GetConfig`）

### 选择后回退默认皮肤

通常是脚本加载异常：

- **语法错误**：检查大括号、分号等
- **构造签名不匹配**：必须有 `(SkinInfo, IStorageResourceProvider, IResourceStore<byte[]>)` 构造函数
- **引用受沙箱限制的 API**：避免使用文件系统、网络等危险 API
- **缺少 using 引用**：根据编译错误补充命名空间
- **类型名称冲突**：确保类名唯一，不与系统类型冲突

### 热重载不生效

1. 确认文件确实保存在 `EzResources/ScriptedSkin/` 下
2. 检查文件扩展名是否为 `.csx`
3. 查看日志中是否有重载相关消息
4. 尝试重启游戏重新扫描

### 资源文件找不到

1. 确认资源文件与 `.csx` 在同一目录
2. 检查文件名拼写（区分大小写）
3. 确保 `skin.ini` 格式正确
4. 在脚本中使用 `Textures?.Get("filename")` 而非硬编码路径

## 9. 推荐实践

### 代码组织

- **提供完整的 CreateInfo()**：包含 Name、Creator、Protected、InstantiationInfo
- **Name 使用稳定值**：避免频繁改名影响识别和存档关联
- **Creator 填真实作者标记**：方便列表辨识和版权追溯
- **先跑主脚本，再加 Mania transformer**：逐步开发，避免同时调试多个文件

### 开发习惯

- **小步迭代**：每次修改一个小功能，保存测试后再继续
- **善用日志**：使用 `Logger.Log()` 输出关键状态和调试信息
- **备份重要版本**：热重载会直接覆盖，建议用 Git 或手动备份
- **注释关键逻辑**：`.csx` 文件中添加注释说明设计意图

### 性能考虑

- **避免在 GetDrawableComponent 中创建大量对象**：可能导致每帧分配
- **缓存常用资源**：在构造函数中加载并复用
- **合理使用虚样本**：不需要真实音效时使用 `SampleVirtual`

### 兼容性

- **测试不同分辨率**：确保 HUD 元素在各种屏幕尺寸下正常显示
- **考虑不同规则集**：Osu、Taiko、Catch、Mania 可能需要不同的处理
- **尊重用户设置**：不要强制覆盖用户偏好的设置项

## 10. 参考

- 总入口：`docs/SCRIPTED_SKIN_README.md`
- 说明文档：`docs/SCRIPTED_SKIN_OVERVIEW.md`
- API 文档：`docs/SCRIPTED_SKIN_API.md`
- 示例：`docs/TestScriptedSkin/`
