[README.md](https://github.com/user-attachments/files/36819800/README.md)
# ClassBioArsenal Affix Gems

> 非官方附属模组 / unofficial addon for [ClassBioArsenal](https://modrinth.com/mod/classbioarsenal) (1.20.1, Forge 47.x).
> 通过 ClassBioArsenal 的公开 `AffixAPI`，把武器/防具上的词条提取、重铸并封存进**词条宝石**，再注入其他装备。

![items](docs/item-textures-preview.png)

## 功能一览

| 物品 | 说明 |
| --- | --- |
| **词条宝石** `cbgems:affix_gem` | 空宝石可以携带一个词条（保存词条 id、等级，以及武器/防具类型）。它在物品栏里以 64 个为一组堆叠；完全相同的词条宝石会叠在一起。 |
| **重铸之石** `cbgems:reforge_stone` | 用于重铸词条等级（提取时重铸、或单独重铸宝石）。击杀敌对生物有 10% 概率掉落，也可以合成。 |
| **便携重铸台** `cbgems:portable_reforge_table` | 手持右键打开词条重铸界面。 |
| **词条宝匣** `cbgems:affix_cache` | 右键开启，从当前数据包的全部武器/防具词条中按权重随机开出一个已封存的词条宝石（方便在不拆装备的情况下获取词条）。**开出的词条等级最高 5 级**（受 `affixCacheMaxLevel` 控制，且不超过词条自身 `max_level`）。 |

### 重铸台怎么用

1. 把**武器/防具**放进左侧「装备」槽——只接受 ClassBioArsenal 能识别的武器/防具（原版剑/斧/三叉戟/盔甲，或数据包 `allowed_weapons` / `allowed_armors` 里的任意物品）。
2. 把 1 个**空词条宝石**放进「词条宝石」槽。
3. 用 `<` `>` 选择装备上的一个词条，然后：
   - **提取**：把该词条原样封入宝石，装备失去该词条（不消耗重铸之石）。
   - **重铸**：按概率重掷该词条等级（1~10 级，概率见下表），再封入宝石；装备失去该词条，消耗 1 个重铸之石。重铸可能失败：失败时消耗 1 个重铸之石，装备和空宝石保持不变。
4. **注入**：装备槽放目标装备、宝石槽放已封存的宝石，点击「注入」。
   - 同名词条会被升级到宝石等级（不会降级，也不会覆盖已有更高等级）。
   - 新词条会检查当前稀有度的 `max_affixes` 上限（可在配置中关闭）。
   - 会遵守物品规则里 `blocked_affixes`（可在配置中关闭）。
   - 宝石类型（武器/防具）必须和装备匹配。
5. **重铸宝石**：只放宝石和重铸之石（装备槽可留空），点击后按同样的概率表重掷宝石里词条的等级，消耗 1 个重铸之石；失败时宝石等级不变，只消耗重铸之石。

关闭界面时，重铸台三个槽位里的物品会自动退回玩家背包（放不下则掉在脚边）。

### 重铸概率（1.0.2）

**重铸**和**重铸宝石**使用同一张概率表：先判定失败，再按权重决定等级。默认值如下：

| 结果 | 概率 |
| --- | --- |
| 失败 | 35% |
| 1 级 | 50% |
| 2 级 | 4.6% |
| 3 级 | 2.8% |
| 4 级 | 2.0% |
| 5 级 | 1.5% |
| 6 级 | 1.2% |
| 7 级 | 1.0% |
| 8 级 | 0.8% |
| 9 级 | 0.6% |
| 10 级 | 0.5% |

- 1 级最高（50%），10 级最低（0.5%，不超过“最高等级最高 5%”的限制）。
- 如果掷出的等级超过该词条自身的 `max_level`（例如某词条最多 5 级而掷出 6 级），本次重铸也算失败；因此低上限词条的实际失败率会高于 35%。
- 词条 `max_level` 大于 10 时，重铸最多也只能得到 10 级。
- **提取**不受概率影响，仍然必定成功、不消耗重铸之石；**注入**也不受影响。

> 重铸只改变**词条等级**，不会改变词条种类，也不会凭空创造新的词条效果。词条种类、数值曲线、最大等级、颜色等都来自 ClassBioArsenal 当前的数据包（`weapon_system/affixes.json`、`armor_system/armor_affixes.json` 等）。

### 配方

所有配方都是普通原版配方，可用任何配方查看器查看，也会自动解锁到配方书。

| 产物 | 配方 |
| --- | --- |
| 词条宝石 ×2 | 3 × 紫水晶碎片 + 1 × 钻石（无序） |
| 重铸之石 ×2 | 2 × 紫水晶碎片 + 1 × 青金石 + 1 × 金锭（无序） |
| 便携重铸台 ×1 | 紫水晶碎片 / 金锭 / 工作台，按「紫-金-紫 / 金-工作台-金 / 紫-金-紫」摆放 |
| 词条宝匣 ×1 | 4 × 重铸之石 + 1 × 钻石 + 2 × 紫水晶碎片（无序） |

另：击杀敌对生物（`Enemy`）时有 10% 概率掉落 1 个重铸之石（`reforgeStoneDropChance` 可调）。

## 兼容性设计

这是本附属最核心的部分：

- **只用基础模组的公开 API**：`AffixAPI`（`isWeapon` / `isArmor` / `setItemAffix` / `removeItemAffix` / `rerollItem` / 词条定义查询）以及它公开的 `ConfigManager` 配置字段。没有复制、改写或反射私有逻辑。
- **词条定义运行时读取**：宝石只存 `Id`、`Level`、`Kind`（`CBAffixGem` NBT）。名称、描述、颜色、`max_level`、权重都在使用时从当前数据包读取。数据包换了词条、调了数值、加了新词条，宝石会立即跟着变化；如果词条被删除，宝石仍保留数据并显示「当前数据包已不存在该词条」，不会崩溃。
- **支持所有基础模组识别的装备**：不只原版，还包括数据包 `allowed_weapons` / `allowed_armors` 里的模组武器/防具、通过 `AffixAPI.registerWeaponAffix` 等 API 注册的扩展。我们只通过 `AffixAPI.isWeapon/isArmor` 判断，不硬编码物品列表。
- **不破坏 NBT**：只通过基础模组的 `WeaponStats`/`ArmorStats` 存取，保留装备上的其他 NBT、等级、经验、稀有度、其它词条；宝石只在自己的 `CBAffixGem` 子标签里写数据。
- **初始化走基础模组自己的逻辑**：对还没被 ClassBioArsenal 处理过的装备（没有 `WeaponStats`/`ArmorStats` 的新物品）做「注入」时，调用 `AffixAPI.rerollItem(stack, true, true)` 让基础模组按其数据包规则生成稀有度与词条，然后再注入宝石。
- **尊重数据包规则**：默认检查 `item_rules.blocked_affixes` 与稀有度 `max_affixes`；可在配置中关闭（见下）。
- **纯服务端逻辑**：所有改动物品的操作都在服务端校验并执行；界面只发一个动作包。支持单人、多人服务器（客户端也要装本附属）。
- **无 Mixin / 无 ASM / 无自定义配方类型**：只注册 4 个物品、1 个菜单类型、1 个简单网络通道、1 个事件监听；不会与其他模组抢注册表或改写战利品表。
- **可配置**：`config/cbgems-common.toml`

  ```toml
  respectRarityLimits = true      # 注入新词条时遵守稀有度 max_affixes
  respectBlockedAffixes = true    # 注入时遵守物品规则 blocked_affixes
  reforgeStoneDropChance = 0.10   # 敌对生物掉重铸之石概率，0 为关闭
  affixCacheMaxLevel = 5          # 词条宝匣开出的最高词条等级（仍受词条自身 max_level 限制）
  reforgeFailureChance = 0.35     # 重铸/重铸宝石的失败概率；失败消耗 1 个重铸之石，结果不变
  reforgeLevelWeights = [50.0, 4.6, 2.8, 2.0, 1.5, 1.2, 1.0, 0.8, 0.6, 0.5]  # 1~10 级相对权重
  ```

  `affixCacheMaxLevel` 只限制**词条宝匣**的随机结果；`reforgeFailureChance` 和 `reforgeLevelWeights` 只作用于**重铸**与**重铸宝石**。
  `reforgeLevelWeights` 的 10 个数依次对应 1~10 级，权重越高概率越高；默认权重相加为 65，配合 35% 失败率正好是上面那张表。修改权重后，成功时按新的权重比例分配；超过词条 `max_level` 或 10 级的结果仍按失败处理。受此影响，`max_level` 小于 10 的词条，实际失败率会高于 35%。

- **依赖范围**：Minecraft 1.20.1、Forge `[47,)`、ClassBioArsenal `[1.5,)`（`mods.toml` 中声明为必需且 `AFTER`）。宝石里存的是基础模组自己的词条 id，所以即使以后基础模组增加词条或改数值，旧宝石也不会失效。

## 安装

1. 将 ClassBioArsenal 与 `cbgems-1.0.2.jar` 一起放进 `mods/`。
2. 客户端与服务端都需要安装（物品、界面和网络包是双边注册的）。

## 构建

需要 **JDK 17** 和网络（Gradle 会下载 Forge 1.20.1 MDK 依赖）。

ClassBioArsenal 没有发布到 Maven；本仓库**不包含**基础模组的 jar。构建前请把发布版 jar 放到：

```
libs/classbioarsenal-1.5.1.jar
```

（`libs/*.jar` 已在 `.gitignore` 中排除，避免在开源仓库里再分发第三方模组。）

然后：

```bash
# Windows
gradlew.bat build

# Linux/macOS
./gradlew build
```

产物：`build/libs/cbgems-1.0.2.jar`。

> 开发时可以用 `gradlew runServer` / `gradlew runClient` 试跑：把 `classbioarsenal-1.5.1.jar` 复制到 `run/mods/`，并在 `run/eula.txt` 写入 `eula=true`。

## 验证情况（开发时的自测）

- `gradlew clean build` 通过，产物 `cbgems-1.0.2.jar` 约 58 KB，重映射后的类只引用 SRG 名称（与 Forge 生产环境一致）。
- 在 Forge 47.4.0 开发服务器 + ClassBioArsenal 1.5.1（从源码构建的官方名开发版）启动成功：
  - `cbgems` 正常加载，配置 `config/cbgems-common.toml` 自动生成；
  - 4 个配方全部被 RecipeManager 接受（已修正过一次 `affix_cache` 的命名空间错误）；
  - 1275 个进度（含本模组的配方解锁）加载无报错。
- 用临时自测（启动时在服务端事件里跑真实 ItemStack，发布源码中已移除）验证：
  - 词条宝石 NBT 写入/读取往返；`AffixAPI` 正确识别剑并生成属性；
  - 提取/注入/重铸宝石的基础流程、物品消耗和 NBT 联动（1.0.0 起）；
  - 词条宝匣等级上限（1.0.1）：2000 次抽样 `minLevel=1 maxLevel=5`，`histogram=[0, 455, 385, 386, 383, 391]`；
  - 重铸概率（1.0.2）：200000 次抽样得到 `failure=34.82% Lv1=50.13% Lv2=4.57% Lv3=2.78% Lv4=2.06% Lv5=1.51% Lv6=1.23% Lv7=0.99% Lv8=0.81% Lv9=0.61% Lv10=0.49%`，概率逐级递减；`maxLevel=5` 时 `failure=39.01%` 且不会出现 6 级及以上；实际失败路径验证了“消耗 1 个重铸之石、词条保留、空宝石不变”。
  自测全部通过（`[selftest] PASSED`）。
- **未做**：图形客户端里的手动界面点击测试（构建环境是无头服务器），以及用正式 SRG 版基础模组 jar 的生产环境联调。界面代码（菜单、按钮、网络包）已通过编译；建议首次进游戏时先备份存档。

## 更新日志

### 1.0.2
- 重铸与重铸宝石新增概率：默认 35% 失败；1~10 级分别有概率，1 级最高 50%，10 级最低 0.5%，等级越高概率越低。
- 重铸失败消耗 1 个重铸之石，装备/宝石和词条等级保持不变；概率可通过 `reforgeFailureChance`、`reforgeLevelWeights` 调整。
- 重铸最高只能得到 10 级；掷出超过词条自身 `max_level` 的等级也按失败处理；提取、注入、词条宝匣均不受影响。

### 1.0.1
- 词条宝匣开出的词条等级上限改为 **5 级**（配置项 `affixCacheMaxLevel`，默认 5；仍不超过词条自身 `max_level`）。
- 词条宝匣 1~5 级基本均匀，不再出现 6 级及以上；`max_level` 小于 5 的词条按自身上限截断。
- 更新中英文物品提示与 README。

### 1.0.0
- 首个版本：词条宝石、重铸之石、便携重铸台、词条宝匣，以及提取/重铸/注入/重铸宝石功能。

## 项目结构

```
classbioarsenal-affix-gems/
├── build.gradle / settings.gradle / gradlew(.bat)   ForgeGradle 6, Gradle 8.1.1
├── libs/                                            本地编译用 classbioarsenal jar（不提交）
├── docs/item-textures-preview.png                   物品贴图预览
└── src/main/
    ├── java/com/laofel/cbgems/
    │   ├── CBGems.java                              模组入口、注册
    │   ├── ModItems.java / ModMenus.java            物品与菜单类型
    │   ├── ReforgeConfig.java                       服务端配置
    │   ├── gem/GemData.java                         词条宝石 NBT 编解码
    │   ├── util/AffixLists.java                     直接从装备 NBT 读取词条（客户端安全）
    │   ├── util/AffixDisplay.java                   词条名称/颜色/定义查询
    │   ├── item/                                    4 个物品
    │   ├── menu/ReforgeMenu.java                    3 槽位菜单 + 快捷移动/关闭返还
    │   ├── menu/ReforgeActions.java                 全部玩法逻辑（服务端）
    │   ├── network/                                 动作包与通道
    │   ├── client/ReforgeScreen.java                无贴图自绘界面
    │   └── event/DropEvents.java                    重铸之石掉落
    └── resources/
        ├── META-INF/mods.toml
        ├── assets/cbgems/                           lang / 模型 / 贴图
        └── data/cbgems/                             配方 / 配方解锁进度
```



## 许可证

[MIT](LICENSE)。本附属代码为原创实现；ClassBioArsenal 及其数据归原作者 JoBackRer 所有，本仓库不包含也再分发其代码或资源（词条定义由基础模组在运行时提供）。
