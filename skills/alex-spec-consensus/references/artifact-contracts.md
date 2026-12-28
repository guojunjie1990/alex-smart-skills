# 交付物合同

以下是通用最小字段，项目可增加字段，但不得省略支持审查和复现所需的信息。

## 1. 工作流规格

每条规范规则有稳定 rule_id，正文尽量使用可判定语言。

每个操作至少记录：

| 字段 | 内容 |
| :--- | :--- |
| operation_id / rule_id | 稳定标识和来源 |
| actor | 允许执行的角色或进程 |
| preconditions | 身份、状态、输入和环境前置 |
| trigger | 用户操作、消息、恢复或定时事件 |
| ordered_steps | 有序步骤及权威决策者 |
| writes | 涉及的表、文件、版本和事件 |
| transaction | 原子边界、并发与幂等 |
| success | 可观察完成条件和状态迁移 |
| failure | 拒绝、回滚、异常终态和恢复入口 |
| audit_evidence | 操作者、时间、输入/输出摘要和证据位置 |
| test_refs | 对应案例ID |

明确禁止事项。不能只描述成功路径。

## 2. 数据合同

### 实体与身份

记录内部永久 ID、外部可修改标识、规范化、唯一性、归属、生命周期和引用策略。外部标识变化不能意外改变历史归属。

### 状态与版本

为状态机列出合法迁移、操作者、前置条件和异常终态。区分草稿、待确认、已确认、已引用、退役和归档。定义相同内容、未引用修改、已引用修改、陈旧确认和并发保存的处理规则。

### 写操作矩阵

| 操作 | 前置校验 | 事务内写入 | 文件动作 | 审计事件 | 并发/幂等 | 回滚与事后状态 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 每个写操作一行 | 精确输入与权限 | 表/行/版本 | 暂存、发布、清理 | 唯一事件及摘要 | 重读、条件更新 | 可查询结果 |

禁止“数据库事务成功”与“外部动作完成”互相替代。外部回执、文件发布和数据库提交分别定义证据。

### 迁移与文件

迁移记录源版本、目标版本、备份、校验、失败回滚、重复执行和旧数据兼容。文件资产记录原始身份、相对路径、字节数、摘要、保留原因、引用闭包和清理状态。物理删除必须晚于业务和证据校验。

## 3. 规范场景清单

~~~text
scene_id | title | workflow_refs | actor | entry_state | primary_actions |
data_dependencies | error_states | exit_state | aliases | test_refs
~~~

- 场景按业务意图和状态变化定义，不按视觉稿页数定义。
- 同一确认过程中的融合/棋盘格等展示模式可列为 aliases。
- 冻结后新增场景必须引用新规则或新风险，不得为数量目标拆分。

## 4. 测试案例库

建议同时维护可读文档和 CSV/JSON。CSV 最小表头：

~~~csv
case_id,title,source_refs,kind,priority,preconditions,environment,steps,expected,actual,status,evidence,blocked_reason
~~~

字段约定：

- source_refs：一个或多个 rule_id、scene_id 或操作ID；
- kind：UI、service、database、protocol、migration、recovery 等；
- environment：单元、集成、模拟器、回放、真实环境；
- steps：有序、可复现，包含必要输入；
- expected：执行前从规格填写；
- actual：实际观察；初始为“未执行”；
- status：NotRun、PASS、FAIL、Blocked；
- evidence：日志、数据库快照、协议记录、截图或报告路径；
- blocked_reason：缺失环境、解除条件和影响范围。

状态纪律：

1. 未执行不能写 PASS；
2. 环境缺失写 Blocked，不写 FAIL 来暗示实现有错；
3. 模拟器、fake、离屏 UI 和真实环境分别标注；
4. 截图只证明可见外观，不自动证明业务事务；
5. 失败后保留实际结果和证据，修复后追加执行记录；
6. 不用硬编码结果、删除断言或修改预期制造通过。

## 5. 追踪矩阵

~~~text
rule_id | workflow_operation | data_contract | scene_ids | case_ids |
implementation_step | verification_status | evidence | open_gap
~~~

追踪用于发现遗漏和变更影响，不是为了生成看似完整的表格。无对应项时写明原因和阻断范围。

## 6. 实施步骤与节点记录

每个步骤包含：

~~~text
step_id
objective and non-goals
dependencies
allowed implementation scope
observable deliverables
selected case IDs
required regressions
fail-closed capabilities
verification owner
merge/integration conditions
~~~

完成后追加节点记录：实际改动、测试环境和计数、失败与修复轮次、独立结论、集成复验、未实现边界和遗留 Blocked。

## 7. 机器校验

至少自动校验：

- ID 唯一且引用可解析；
- CSV/JSON 可解析、行数和字段完整；
- 状态枚举与实际/Blocked 字段一致；
- 统计来自同一清单；
- 场景别名未重复计数；
- 追踪矩阵没有静默丢失规则；
- 文档、清单和最终签署指向同一版本。

校验脚本只能验证结构和一致性，不能把未执行案例自动判为 PASS。
