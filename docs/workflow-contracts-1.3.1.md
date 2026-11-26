# Workflow and Contract Update — 1.3.1

The public suite remains **55 generic Isaac Skills**. Its source is this
repository's `skills/`; install selected packages in user/project
`.agents/skills`. Target-specific overlays and personal policies remain local.

## 已调整的七类限制

| 旧限制 | 当前规则与保留的技术约束 |
| --- | --- |
| 至少两个调用者才能抽库 | 明确的存档隔离、外部接口适配或已批准基础设施可有一个消费者；说明职责与实例所有权，避免假想复用 |
| 附近用了 pcall 才允许用 | 按失败是否可恢复、可选能力及既定降级判断；保留诊断，程序错误不静默吞掉 |
| 路由固定格式、选完就停 | 按需要选 Skill 后继续已授权工作；只要求分析/计划时遵守该范围 |
| 不得读参考 Mod | 允许明确请求的源码比较及解决具体问题所需阅读；引用不等于引入依赖的授权 |
| 每次改 callback 都新增测试 | 优先复用足够的已有覆盖；变化或真实缺口才补测试，实际登记、过滤、返回和关键顺序仍须有证据 |
| 持续主动效果一律填写完整状态表 | 简单计时效果说明开始、计时、结束与清理；复杂分支写清转换，owner/slot、clock、重复使用和退出责任仍保留 |
| 每个 Skill 强制 Final Review/TBD 清单 | 合并相关结果，复用已确认决定，按任务报告证据和真正未决事项；不强制标题、字段顺序或重复确认 |

The shared decision/discovery reference is linked from each Skill rather than
copied into every entry. Repository checks verify the link and reject the old
mandatory-response blocks; static checks do not prove AI behavior.

## 两项持久化开发合同

- 新增或修改公共库，同批保存详细参数/返回、加载与实例、调用时机、副作用、引用/副本、生命周期、实际消费者及检查入口。说明保存在目标项目，不能只留聊天，也不强制统一文档目录。见 [public-library-usage](../skills/isaac-mod-architecture/references/public-library-usage.md)。
- 新写或实际触及的 handler 与绑定同文件紧邻。需要保留提前定义或交错安装时，在 handler 后声明显式 installer，装配层在原位置调用；保持原守卫、循环、priority、filter、函数身份与返回值。见 [callback-registration](../skills/isaac-mod-architecture/references/callback-registration.md)。

This release also includes the current local generic references and executable
examples for deferred tasks, method adapters, prediction queries, paired-player
topology and art validation. No gameplay implementation or private project API
is imported into the public plugin.

## 归档与检查

[deprecated/](../deprecated/README.md) contains 25 superseded generic copies,
outside the loaded Skill root. The former project-specific copies stay in the
target project's own archive. License and third-party notices remain applicable.

Run `tests/test-skill-repository.ps1`, `tests/test-repentogon-tools.ps1` and the
affected per-package tests with available Python/Lua/PowerShell runners. Compare
an installed copy with `tests/test-installed-skill-parity.ps1 -InstalledSkillRoot
<actual-path>`; matching files do not establish in-game correctness.
