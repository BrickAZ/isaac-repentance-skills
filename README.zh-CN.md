# Isaac Repentance Skills

[English](README.md) | 简体中文

一套专门用于《以撒的结合：忏悔》模组开发的 Codex Skills。它帮助 AI 先读取
真实项目，再处理机制、回调、实体、资源、状态、兼容与验证，减少“代码看似合理，
但 API、坐标、资源链或生命周期其实写错了”的情况。

本仓库不是模组本体，也不是要求所有项目套用同一份模板。安装后，你仍然可以像
平常一样描述需求；Codex 会根据任务选择合适的 Skill，并以目标模组和官方 Isaac
API 为准。

## 它能帮你做什么

- **先发现再实现**：寻找真实入口、模块、XML、资源路径、注册方式和测试命令，不凭空编造项目事实。
- **拆分高风险机制**：分别处理道具、卡牌、饰品、角色、使魔、实体、Boss、房间、维度、解锁、伤害和随机数等合同。
- **分清视觉表面**：区分彩色道具图、ESC My Stuff、Pickup、卡面、HUD、角色皮肤、挂饰、肖像和 ANM2，而不是拿一张 PNG 到处复用。
- **约束回调和状态**：明确 callback 过滤器、返回值、所有者、多人隔离、SaveData 和房间/楼层/重开清理。
- **默认兼容其他模组**：只处理当前模组拥有的实体、替换和状态，不全局删除未知内容。
- **诚实报告证据**：静态检查、隔离测试、模拟运行和游戏内验证分开报告，不把“测试桩没报错”写成“实机已经通过”。

## 适用范围

本仓库只适用于《以撒的结合：忏悔》模组开发，不是通用编程 Skill，也不适用于
其他游戏、引擎或应用开发。

这些 Skills 是自包含的。使用者不需要下载 YSD、东方、Samael、愚昧、
neverbrith 或其他参考模组。参考模组只用于构建和验证规则，不是运行前置。

默认实现顺序是：

1. 目标模组已经确认的代码与资源；
2. 官方 Isaac API；
3. 项目明确声明或用户明确要求的第三方库。

CuerLib、EID、MCM、StageAPI、REPENTOGON 等均不被默认视为必需前置。
项目声明或用户明确的长期选择可以将 REPENTOGON 设为 required；已经决定后直接执行，
不用重复确认。针对新 Mod 的选择不改变现有项目明确的 optional 政策。
已选择扩展表面时，以匹配构建的文档和源码解释精确 API 语义，优先于通用原版建议。

本次 REPENTOGON 参考快照以 **1.1.2g** 为核验基线；它不是所有功能的最低版本，
也不证明用户安装了该版本。每项功能分别记录引入版本、所需修复和实际构建。
参见 [1.3.0 角色切换更新说明](docs/character-switching-1.3.0.md)；此前的
[1.2.0 REPENTOGON 更新说明](docs/repentogon-1.2.0.md)仍然保留。


本轮规则修订见 [1.3.1 工作流与合同更新](docs/workflow-contracts-1.3.1.md)：建库保存详细用法、callback 紧邻函数，并取消机械路由、重复确认和固定输出格式。仓库源码仍在 `skills/`，安装位置是 `.agents/skills`；旧副本放在插件加载范围之外的 [`deprecated/`](deprecated/README.md)。

## 安装

将 `skills/` 下全部 55 个 Skill 目录安装到全局或项目目录。技能之间会相互引用，
例如 `isaac-passive-collectibles` 会读取 `isaac-mod-context` 中的共享规则；
安装完整套件可以保留这些引用。自行精简安装时，需要一并解决跨包引用和辅助技能依赖。

每个目录都应完整复制，包括 `SKILL.md`、`references/`、`scripts/`、`evals/`
和其他配套文件。安装来源仅为 `skills/`，`deprecated/` 保存的是退役副本。
仓库也包含 `.codex-plugin/plugin.json`；这里提供的已验证安装方式是复制技能目录。

### 获取源码

克隆和更新命令需要 Git。Windows 使用 PowerShell，macOS 或 Linux 使用 Bash 等 shell：

```text
git clone https://github.com/BrickAZ/isaac-repentance-skills.git
cd isaac-repentance-skills
```

后续命令都从这个仓库根目录运行。下面的复制命令用于目标位置尚未安装本套件的情况；
已有安装请按[更新已有安装](#更新已有安装)操作。

### 全局安装

全局安装后，这些 Skills 可供本机的 Codex 项目使用。

Windows PowerShell：

```powershell
$target = Join-Path $HOME ".agents\skills"
New-Item -ItemType Directory -Force $target | Out-Null
Copy-Item -Recurse ".\skills\isaac-*" $target
```

macOS 或 Linux：

```bash
mkdir -p ~/.agents/skills
cp -R skills/isaac-* ~/.agents/skills/
```

### 仅安装到一个项目

将全部 55 个目录复制到 `<mod-root>/.agents/skills/`，即可在该模组项目内使用。
请将示例模组路径替换为实际项目路径。

Windows PowerShell：

```powershell
$modRoot = "C:\path\to\your-mod"
$target = Join-Path $modRoot ".agents\skills"
New-Item -ItemType Directory -Force $target | Out-Null
Copy-Item -Recurse ".\skills\isaac-*" $target
```

macOS 或 Linux：

```bash
mod_root="/path/to/your-mod"
mkdir -p "$mod_root/.agents/skills"
cp -R skills/isaac-* "$mod_root/.agents/skills/"
```

### 更新已有安装

向现有目录覆盖复制会合并内容，新版已经删除的文件可能继续留在安装目录中，导致
一致性检查失败。更新时按完整目录替换本套件的旧包：

1. 在源码 checkout 中先妥善保存本地修改，再运行 `git switch main` 和
   `git pull --ff-only`。若 Git 报错，解决后再使用该源码安装。
2. 确认实际使用的安装位置：全局目录，或目标模组的 `.agents/skills/`。
3. 在所有 Skill 发现目录之外创建备份，例如 `~/isaac-skills-backup-<日期>/`。
   将安装位置中与当前仓库 `skills/` 下目录同名的旧包整体移入备份。
   保留无关技能、项目扩展和个人策略。如果某次发布移除了整个技能，依据更新说明或
   上一版源码确认其名称，再将对应退役目录一并移入备份。
4. 重新执行上面的全局或项目内复制命令。检查通过前保留备份；本地自定义内容应先
   对照新版审核，再决定是否恢复。
5. 对同一安装位置运行安装一致性检查。它会比较当前源码中的每个包，因此预期安装
   完整套件；源码中不存在的其他独立安装目录不在此检查范围内。

安装或更新后，重新打开一个 Codex 任务，让 Codex 重新发现 Skills。

### 检查安装是否完整

下列 `.ps1` 检查已经在 Windows 的 Windows PowerShell 下验证。
Windows 上安装 PowerShell 7 后，也可以将命令中的 `powershell` 换为 `pwsh`。
上面的 macOS/Linux 复制命令不代表检查脚本已经具备跨平台验证结果；这些脚本在
macOS/Linux 上的执行情况仍未验证。

从仓库根目录检查默认全局安装：

```powershell
powershell -ExecutionPolicy Bypass -File tests/test-installed-skill-parity.ps1
```

项目内安装需要传入实际的 Skill 目录：

```powershell
powershell -ExecutionPolicy Bypass -File tests/test-installed-skill-parity.ps1 -InstalledSkillRoot "C:\path\to\your-mod\.agents\skills"
```

此检查只需要 PowerShell，不需要 Python 或 `quick_validate.py`。它检查当前套件中
缺失的包与文件、内容差异，以及包内残留的多余文件。通过说明安装文件与本次 checkout
一致，不证明 Codex 已发现技能或游戏行为正确；下文的仓库审计需要单独运行。

## 快速使用

多数情况下不需要背 Skill 名称。打开目标模组项目，直接描述需求即可：

```text
给这个《以撒的结合：忏悔》模组新增一个被动道具：持有时伤害 +1。
先发现项目入口、道具注册方式和现有属性实现；不要假设第三方前置。
品质、池子和解锁方式没有决定的部分保持 TBD，并提醒我决定。
```

需要严格限定过程时，可以显式指定 Skills：

```text
使用 isaac-mod-context、isaac-collectible-registration、
isaac-passive-collectibles 和 isaac-callback-contracts。
先输出发现项，再实现并分别报告静态检查与尚未完成的实机验证。
```

新建 REPENTOGON 项目或明确要求迁移时，可以使用开发入口：

```text
使用 isaac-repentogon-dev。这个新 Mod 已确定 required REPENTOGON。
先发现项目和构建，再通过 callbacks/content/world/UI 的专属合同实现已授权功能。
保留我决定的机制和数值。
```

专项任务可直接使用 `isaac-repentogon-callbacks`、`isaac-repentogon-content`、
`isaac-repentogon-world` 或 `isaac-repentogon-ui`；compat 负责门禁与加载边界。
dev 负责把授权工作落实到实现与验证，不把路由清单当成完成。

只想审查、不允许修改文件时，应把边界直接写进提示词：

```text
这是只读审查。不要修改文件。
检查这个世界跟随 Sprite 是否混用了世界坐标、屏幕坐标、PositionOffset
和 callback RenderOffset；主动查证项目/API 技术事实，证据不足时标明
Unverified — discovery required。
```

路径、ID、API 签名、回调所有者、构建和测试命令属于 Agent 应主动发现的技术事实。
查证后仍缺证据时，标为 `Unverified — discovery required` 并说明具体限制；
不能把查文档和常规实现选择丢给用户决定。

只有真正未决的用户选择使用以下标签，并说明它影响什么：

```text
TBD — user decision required
```

平衡数值、池子、权重、解锁条件、美术、机制、依赖政策和持久化语义仍归用户决定。
已接受的选择继续构成授权；仅会替用户决定未决选项的那项修改需要等待，
独立的技术发现和已授权实现可以继续。

## 工作方式

一次任务通常只需要一个主 Skill 和少量辅助 Skill：

1. `isaac-repentance-router` 判断需求属于哪个领域；
2. `isaac-mod-context` 发现目标模组的真实结构；
3. 领域 Skill 定义机制、资源、状态和兼容边界；
4. `isaac-testing-debugging` 与 `isaac-validators` 区分能自动证明和仍需实机确认的内容。

Skills 提供的是决策合同，不是固定代码模板。目标项目已经存在的正确模式和用户明确
给出的设计，始终优先于通用建议。

## 能力概览

| 领域 | 覆盖内容 |
| --- | --- |
| 项目与可靠实现 | 项目发现、架构、机制合同、callback、状态、性能、测试和静态校验 |
| 实体与战斗 | 注册实体、使魔、魂火、NPC/Boss、弹幕、异常状态和自定义角色 |
| 世界与空间 | 房间、楼层、GridEntity、多房间区域和独立 Dimension |
| 道具与进度 | 主动/被动、注册、卡牌、饰品、经济、商店、联动、奖励、挑战和解锁 |
| 运行规则 | 伤害、生命、诅咒、重掷、移除、随机数和形态变身 |
| 资源与兼容 | ANM2、角色美术、换皮覆盖、音效、HUD、多语言及已声明的第三方 API |
| REPENTOGON 开发 | required/optional 门禁、项目起步、原生内容、扩展回调、世界 API、RNG 和 ImGui |

## 完整 Skill Map

### 项目发现与可靠实现

| Skill | 作用 |
| --- | --- |
| `isaac-mod-context` | 发现真实入口、资源、XML、依赖、加载器封装、导出与实例所有者和验证命令。 |
| `isaac-mod-architecture` | 处理模块导出、共享实例、include/require、依赖顺序、公共查询／效果接口和注册归属。 |
| `isaac-repentance-router` | 为陌生需求选择一个主 Skill，并控制辅助 Skill 的数量。 |
| `isaac-mechanic-contracts` | 先定义机制的输入、结果与边界，再选择实现。 |
| `isaac-callback-contracts` | 选择 callback、过滤器、注册时机和返回值。 |
| `isaac-state-lifecycle` | 管理运行期状态、SaveData、模块缓存与旧闭包替换，以及房间、重开和死亡清理。 |
| `isaac-performance-hotpaths` | 审核逐帧扫描、重复 Spawn 和其他性能热点。 |
| `isaac-testing-debugging` | 分层复现与验证，检查加载器差异、查询副作用、重载和各原生 UI 表面的证据。 |
| `isaac-validators` | 检查 XML、资源引用、重复 ID、常见回调和本模拥有的实体生成链。 |

### 实体与战斗

| Skill | 作用 |
| --- | --- |
| `isaac-entities` | 处理注册实体、碰撞、生命周期和视觉载体。 |
| `isaac-familiars` | 处理跟随物生成、所有权、多玩家和重生。 |
| `isaac-wisps-virtues` | 处理 Book of Virtues、`wisps.xml`、魂火来源、重复使用、容量、死亡和资源映射。 |
| `isaac-npc-boss-ai` | 设计 NPC/Boss 状态机和攻击节奏。 |
| `isaac-projectile-combat` | 管理弹幕归属、伤害、命中和清理。 |
| `isaac-status-effects` | 管理异常状态的目标资格、来源、持续、叠加/刷新、免疫、周期伤害与清理。 |
| `isaac-players-characters` | 开发自定义角色和 Tainted 变体。 |
| `isaac-character-switching` | 处理局中真实 PlayerType 切换、生命能力投影、双体拓扑、所有权迁移和失败补偿。 |

### 世界与空间

| Skill | 作用 |
| --- | --- |
| `isaac-rooms-stages` | 处理单房、楼层、门、房间拓扑和切层。 |
| `isaac-grid-entities` | 处理 GridEntity 的格子索引、合法位置、碰撞、破坏、归属和房间重访。 |
| `isaac-room-networks` | 处理多个自定义房间组成的独立区域、入口、路线、返回与局部失败。 |
| `isaac-dimensions` | 处理游戏层面的独立 Dimension、跨维度进入/返回、隔离与生命周期。 |

### 道具、掉落与进度

| Skill | 作用 |
| --- | --- |
| `isaac-active-item-mechanics` | 为主动道具提供充能、输入、UI 等机制分流壳。 |
| `isaac-passive-collectibles` | 管理被动道具持有、Cache、失去、重掷和重新获得。 |
| `isaac-collectible-registration` | 处理主动/被动道具 XML，并分开彩色图与原生 ESC My Stuff 图标链。 |
| `isaac-cards-pockets` | 处理卡牌、符文、药丸和口袋物品，分开卡面、Pickup、HUD/EID，并防止空白实体。 |
| `isaac-trinkets` | 处理饰品注册、持有判断、叠加及其独立视觉表面。 |
| `isaac-item-economy` | 审核品质、池子、权重、tags 和解锁后的经济影响。 |
| `isaac-shops-deals-pricing` | 处理商店/交易的运行时价格、购买者、付款、交付、补货和重掷重算。 |
| `isaac-item-synergies` | 定义多道具、饰品和角色联动的归属、叠加与失效边界。 |
| `isaac-transformations-forms` | 处理原版 PlayerForm 查询、自定义套装变身、贡献计数、激活、可逆性和展示分流。 |
| `isaac-reroll-removal-contracts` | 管理重掷、移除、替换后的幂等 reconciliation。 |
| `isaac-rng-determinism` | 管理随机源、抽取边界、种子范围和多人可复现性。 |
| `isaac-rewards-pickups` | 处理奖励选择、已拥有目标的 Spawn/Morph、世界 Pickup 资源链和失败保留原物。 |
| `isaac-challenges` | 处理挑战 XML、起始物品和运行规则。 |
| `isaac-unlocks-progression` | 处理永久解锁、成就、存档、可用性 gate 和独立展示表面。 |

### 伤害、诅咒与运行规则

| Skill | 作用 |
| --- | --- |
| `isaac-damage-health-contracts` | 处理伤害语义、无敌帧、来源归属、递归与致命/复活边界。 |
| `isaac-curses-run-modifiers` | 管理已有诅咒位的运行期增加、抑制、重算和清理。 |

### 资源、文本与集成

| Skill | 作用 |
| --- | --- |
| `isaac-character-art-surfaces` | 拆分角色各类美术表面，并约束原版参考编辑、头发/头饰比例、1× 叠加预览、服装遮挡矩阵和头套式失败。 |
| `isaac-visual-style-translation` | 把同一来源身份转译到玩家、道具、跟班、敌人/Boss、肖像与 UI，并把原生 1× 视觉统一性和技术有效性分开验收。 |
| `isaac-reskins-resource-overrides` | 处理原版角色换皮、纯资源模组、精确路径覆盖、多资源根、运行时换图与加载顺序冲突。 |
| `isaac-anm2-visuals` | 处理 ANM2、Sprite、坐标系、视觉载体和可覆盖的原生 UI 资源基线。 |
| `isaac-audio-render-feedback` | 处理 SFX/音乐注册与格式、播放器职责、解码证据、shader、render 和输入拦截。 |
| `isaac-hud-ui-state` | 管理 HUD/UI 显示、世界坐标转屏幕坐标和短效状态清理。 |
| `isaac-localization-runtime` | 处理运行期多语言和依赖分流。 |
| `isaac-compat-descriptions` | 处理描述同步、可选依赖和兼容层加载关系，并路由具体 API 与共享模块合同。 |
| `isaac-config-options` | 处理配置、SaveData 和可选 MCM 接入。 |
| `isaac-eid-compat` | 处理可选 EID 描述、图标、有效语言、动态只读查询和修改器重新绑定。 |
| `isaac-mcm-compat` | 处理可选 Mod Config Menu 配置界面与重复注册。 |
| `isaac-stageapi-compat` | 处理可选 StageAPI 房间、楼层与版本兼容。 |
| `isaac-repentogon-compat` | 处理 required/optional 依赖与能力门禁、字母补丁、构建证据和 Lua/XML 加载边界。 |
| `isaac-repentogon-dev` | 通过专属合同实现新 REPENTOGON 项目、明确要求的迁移和跨表面功能。 |
| `isaac-repentogon-callbacks` | 处理扩展回调参数与返回链、伤害、库存/innate 所有权、掉落与卸载。 |
| `isaac-repentogon-content` | 处理原生 XML 属性、null 道具、复活标签、自定义缓存、成就和 players.xml。 |
| `isaac-repentogon-world` | 处理 Ambush、RoomConfig、房间放置、描述符与 RNG/权重预览边界。 |
| `isaac-repentogon-ui` | 处理游戏内入口、ImGui 构建／事件、缓存工厂与当前实例、旧回调失效和所属 UI 清理。 |

## 核心约束

- 不编造路径、ID、Variant、SubType、ANM2 动画名、callback 注册位置或第三方 API。
- 不把参考模组的架构、依赖或本地工具当作新项目的默认答案。
- 不用固定运行时 ID 代替 XML 本地 ID 和运行时名称解析。
- 不把 Lua table 当作 `Vector`、`RNG` 或其他 Isaac 引擎对象传给 API。
- 不把世界坐标、视觉偏移、callback 偏移和屏幕坐标混在同一次渲染计算中。
- 不因为一个表面正常，就推断另一个表面的资源链也正常。
- 不清理其他模组可能拥有的卡牌、Pickup、实体、房间、门或状态。
- 用户已经给出的数值和设计优先；只有用户未决定时才提出建议。

## 验证与证据边界

检查都从仓库根目录运行，各自负责不同范围：

| 检查 | 检查范围 | 环境要求 |
| --- | --- | --- |
| `tests/test-skill-repository.ps1` | 55 个源码包的共享规则与内部引用、路由和 README 覆盖、eval 必填字段、兼容技能附带参考文件、证据矩阵条目，以及通过外部校验器检查 frontmatter | PowerShell；完整检查还需要 Python 3 和 `quick_validate.py` |
| `tests/test-installed-skill-parity.ps1` | 当前全部源码包对应的安装副本 | PowerShell 和实际安装路径 |
| 下方 Lua 示例测试 | 使用明确的测试替身验证文档中的模块与 UI 工厂 | `PATH` 上可用的兼容 Lua 解释器 |

仓库审计不会调用安装一致性检查或 Lua 示例测试。完整仓库审计需要 Python 3、
安装在同一解释器环境中的 PyYAML，以及 Codex 的 `skill-creator` 提供的
`quick_validate.py`；这个校验器不随本仓库分发。脚本默认查找 Python，并使用
`~/.codex/skills/.system/skill-creator/scripts/quick_validate.py`。
Windows 上具备这些环境后，运行：

```powershell
powershell -ExecutionPolicy Bypass -File tests/test-skill-repository.ps1
```

自动发现与实际安装位置不符时，显式传入现有解释器和校验器的路径：

```powershell
powershell -ExecutionPolicy Bypass -File tests/test-skill-repository.ps1 -Python "C:\path\to\python.exe" -QuickValidate "C:\path\to\quick_validate.py"
```

缺少 Python 或外部校验器时，可以运行其余仓库检查：

```powershell
powershell -ExecutionPolicy Bypass -File tests/test-skill-repository.ps1 -SkipQuickValidate
```

`-SkipQuickValidate` 会跳过外部校验器提供的 frontmatter 验证；其余检查通过时，
仍应报告这一遗漏。安装文件需要另外运行[安装一致性检查](#检查安装是否完整)。

在 Windows 下，校验脚本会为 `quick_validate.py` 启用 UTF-8，避免系统 GBK 将
合法中文误判为编码错误。

模块接口与重载示例另有可执行检查，从仓库根目录运行：

```text
lua skills/isaac-mod-architecture/tests/test-module-contracts.lua
lua skills/isaac-repentogon-ui/tests/test-developer-panel.lua
```

它们执行文档中的 Lua 工厂，验证共享实例、数据副本、缓存失效、显式效果调用和
旧 UI 闭包清理。加载器与引擎部分由明确的测试替身模拟，不证明原生 `luamod`、
`luareset` 或所有第三方 API 版本都已通过游戏内验收。

证据分为四层：

1. **静态审计**：文件、XML、路径、注册、引用和代码结构；
2. **隔离行为测试**：在测试桩中验证机制分支、类型边界和状态变化；
3. **模拟或受控运行**：验证更接近引擎调用的行为；
4. **游戏内验证**：真实加载、视觉、声音、碰撞、多人和兼容性。

前一层通过不能冒充后一层通过。某项检查未运行时，Skill 应明确写出“未验证”，
而不是用推测补全结果。

## 仓库结构

```text
.codex-plugin/plugin.json  Codex plugin 清单
skills/                    55 个通用 Isaac Skills
deprecated/                退役副本，不安装或加载
docs/                      eval schema、证据矩阵与更新说明
tests/                     仓库审计和安装一致性检查
AGENTS.md                  维护本仓库时必须遵守的 AI 边界
README.md                  英文说明
README.zh-CN.md            中文说明
```

## 反馈问题

当某个 Skill 在真实开发中给出错误方案时，请尽量提供：

- 原始需求；
- Codex 实际给出的方案；
- 目标模组中相关文件或最小复现；
- 最新游戏日志；
- 已完成的静态、脚本和游戏内验证；
- 你认为正确的行为边界。

这类反馈比单纯增加更多规则更有价值，因为它能区分 Skill 缺口、项目事实缺失、
测试桩失真和执行 Agent 没有遵守现有合同。可以通过
[GitHub Issues](https://github.com/BrickAZ/isaac-repentance-skills/issues) 提交。

## 许可证与第三方范围

维护者有权授权的原创 Skill 指令、文档示例、脚本、测试、测试夹具与
插件元数据采用 [MIT 许可证](LICENSE)。允许商用、修改和再分发；
复制或分发副本或实质部分时，应保留许可要求的版权和许可声明。

第三方代码、引用片段、参考项目、游戏素材与商标保留原权利和许可，
不会因本仓库添加 MIT 而被重新授权。使用这些 Skills 开发的模组
也不会仅因此自动采用 MIT。
来源清单与范围见[第三方说明](THIRD-PARTY-NOTICES.md)。
