# rule-baselines 固化规则基准使用交接指南

> 交接对象：新的检查类 skill（及其开发者 / 执行 agent）。
> 目的：说明如何引用 `rule-baselines/` 固化规则基准，对设计文档 / 策划案 / PRD 执行原子规则检查，并产出与既有体系一致的判定产物。
> 资产位置：仓库根 `rule-baselines/`（commit `1bb94d4` 固化，2026-12-02）。

## 一、一句话定位

`rule-baselines/` 是一份**预先固化的规则验收基准库**（杭州麻将：1425 个原子检查点的来源文档），新 skill 拿它当「检查的尺子」：拆检查点 → 对照目标文档 → 按统一口径判定 → 落盘结构化产物。方向是 **基准规则 对照检查 目标文档**，不是从目标文档总结规则。

## 二、资产速览

| 路径 | 内容 | 拆分来源（sourceType） |
|---|---|---|
| `rule-baselines/hzmj/flow-handler/`（总览 + 01~40，41 个 md） | 流程验收规范，每篇固定五段（出现时机/数据记录/界面变化/连带影响/重连回放） | implementation-reverse（实测 584 点） |
| `rule-baselines/hzmj/legacy-prd.md` | 老 PRD 产品基准 | reference-prd（实测 841 点） |

实测口径（2026-11-13 run）：检查点总数 1425，na 464，适用 961。详细契约见 `rule-baselines/hzmj/README.md`。

## 三、快速开始（最小可用三步）

```mermaid
flowchart TD
    A[读基准文件] --> B[拆原子检查点]
    B --> C[对照目标文档判定]
    C --> D[落盘检查点清单与判定明细]
```

1. **读基准**：通读 `flow-handler/*.md` 与 `legacy-prd.md`（每个文件一个 agent，可并行）。
2. **拆检查点**：按第五节规范拆原子检查点，产出检查点清单 JSON。
3. **判定落盘**：拿检查点对照目标文档，按第六节口径逐条判定，按第七节格式落盘。

## 四、完整流程（推荐五阶段）

```mermaid
flowchart TD
    A[阶段1 输入准备] --> B[阶段2 拆检查点]
    B --> C[阶段3 对照判定]
    C --> D{目标文档有该玩法范围}
    D -- 无 --> E[判 na 并写理由]
    D -- 有 --> F[按七态判定并写证据]
    E --> G[阶段4 统计]
    F --> G
    G --> H[阶段5 产物落盘]
```

1. **输入准备**：确定目标文档路径（设计文档 / 策划案 / PRD）与本次 runId（建议 `<日期>-<序号>` 格式）。
2. **拆检查点**：按基准文件拆原子检查点（并行，每文件一个 agent）。
3. **对照判定**：逐检查点在目标文档中找依据；判定 na 必须给出理由。
4. **统计**：以"总数 - na"为分母计算完成率与通过率。
5. **落盘**：按第七节格式写产物文件。

## 五、检查点拆分规范

**拆分标准**：一个原子检查点 = 一条可独立判定的规则要求。具体为：编号条款、表格中的一行（如界面变化表的每个区域）、一句明确的行为约束或边界条件。

**拆分示例**（`flow-handler/11-碰.md`）：碰牌流程拆为多条——桌面进入碰状态 / 副露区记录 / 清最后出牌 / 记牌器扣两张 / 播动画与方言语音 / 从河牌移除被碰牌（仅有进牌时）等。复合行为按可独立判定性拆；无业务价值的碎片不拆。

**ruleId 格式**（沿用既有体系）：`R<基准文件序号>-<三位序号>`，如 `R11-001` 对应 `11-碰.md` 第 1 条。legacy-prd 拆出的检查点建议用独立前缀（如 `RP-001`）避免混淆。

**检查点清单字段**（与 `rtm.json` 的 rules 结构一致）：

```json
{
  "ruleId": "R11-001",
  "file": "flow-handler/11-碰.md",
  "section": "一、数据上记录了什么",
  "sourceType": "implementation-reverse",
  "text": "基准原文（可截断）"
}
```

## 六、判定口径（七态）

| verdict | 含义 | 判定要求 |
|---|---|---|
| pass | 目标文档与基准一致 | 引用目标文档章节 |
| missing | 基准有此要求，目标文档缺失 | 说明缺失位置 |
| incomplete | 目标文档有提及但描述不完整 | 指出缺哪部分 |
| partial | 部分一致 | 指出差异点 |
| conflict | 与基准矛盾（逻辑错误） | 引用双方原文 |
| ambiguous | 描述歧义无法判定 | 说明歧义点 |
| na | 目标文档不含该玩法范围 | **必须写理由** |
| unverified | 尚未检查 | 仅允许出现在收尾前的中间态 |

**统计约定**：适用数 = 总数 - na 数；完成率 = 已判定（非 unverified）/ 适用数；通过率 = pass / 适用数。**na 不能滥用**：目标文档整体不涉及某玩法模块才可判 na，单个细节没写到应判 missing。

## 七、产物格式与落盘约定

**建议落盘路径**：`output/projects/<projectKey>/rule-check/<runId>/`（与既有 `output/projects/hzmj/` 体系对齐）。

| 文件 | 内容 |
|---|---|
| `checkpoints.json` | 检查点清单（第五节格式，数组） |
| `verdicts.json` | 判定明细（relations 格式，数组） |
| `stats.json` | 统计（total / na / applicable / checked / passed / checkRate / passRate） |
| `report.md` | 人类可读报告（按模块分组的问题清单） |

**verdicts.json 单条格式**（与 `rtm.json` 的 relations 结构一致）：

```json
{
  "dimension": "rule-check",
  "targetId": "R11-003",
  "targetRef": "设计文档§3.2",
  "verdict": "missing",
  "evidence": "目标文档 3.2 节仅描述副露展示，未提记牌器扣两张手牌。",
  "issueIds": []
}
```

字段说明：`targetId` 指向检查点 ruleId；`targetRef` 是目标文档中的定位（章节号 / 标题锚点）；若目标文档已做过需求原子化并接入共享需求快照，可增加 `requirementId` 字段（REQ-ID）建立双向关联。

## 八、红线与边界

1. **基准只读**：不得修改 `rule-baselines/` 下任何文件；检查发现基准本身有误时，在报告中以「基准存疑」登记，由人工裁决后更新基准版本。
2. **不虚构基准**：检查点必须能在基准文件中找到原文依据，禁止凭经验补充基准没有的要求。
3. **na 必须给理由**：无理由的 na 视为无效判定，统计时应剔除重跑。
4. **基准是独立副本**：不随 game-prd-check skill 演化；需要新版基准时从原 skill 重新复制并更新 `rule-baselines/hzmj/README.md` 的复制日期记录。

## 九、参考实现索引（可抄的现成代码）

| 能力 | 参考位置 |
|---|---|
| 拆检查点的 agent prompt 写法 | `.opencode-workflows/workflows/game-prd-check.js` L441~454（规则目录提取阶段） |
| 判定与统计口径（适用 = 非 na） | `.opencode-workflows/scripts/rtm-assemble.mjs` L469~495 |
| relations 合并与产物结构 | `.opencode-workflows/scripts/rtm-merge.mjs` |
| 完整判定结果样例（1425 点全量） | `output/projects/hzmj/unified-rtm/20261113/rtm.json`（rules + relations） |
| 需求侧漏提检测思路（章节覆盖率） | `dev-docs/design/2026-12-02-hzmj产物目录生成链路.md` 第四节 |

## 十、FAQ

- **目标文档不是杭州麻将怎么办？**：本库只有 hzmj 基准，其他项目需先固化自己的基准（可参考 flow-handler 的五段式结构逆向整理）放入 `rule-baselines/<projectKey>/`，再按本指南执行。
- **检查点太多跑不完？**：按基准文件分组并行（每组一个 agent）；先跑核心流程（开局/摸牌/出牌/吃碰杠/胡牌结算），重连系列（30~37）可第二批。
- **判定结果互相冲突？**：以基准原文为准；基准与目标文档都模糊时判 ambiguous 并登记，不要强行二选一。
