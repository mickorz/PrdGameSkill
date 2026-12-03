# Rule Baselines 固化规则基准库

独立的规则基准资产目录，从 `.claude/skills/game-prd-check/references/rules/` 复制固化（2026-12-02），供新的检查 skill 引用。**本目录是独立副本，不随 game-prd-check skill 演化**；需要同步新版本时重新复制并更新本文档记录。

## 设计目标

作为「检查的尺子」：把预先固化的游戏规则验收标准拆成原子检查点，对照检查目标文档（设计文档 / 策划案 / PRD）的规则描述是否与基准冲突、遗漏或矛盾。方向是 **基准规则 对照检查 目标文档**，不是从目标文档总结规则。

## 目录结构

```
rule-baselines/
  README.md                  本文件（总契约）
  使用交接指南.md             给新检查 skill 的接入指南（如何引用本库执行检查）
  hzmj/                      杭州麻将项目基准
    README.md                基准明细（来源、统计、引用契约）
    flow-handler/            41 个流程规范（总览 + 01~40 号）
    legacy-prd.md            老 PRD 产品基准（杭州麻将产品需求文档PRD.md）
```

新 skill 接入请从 `使用交接指南.md` 开始；本 README 与 `hzmj/README.md` 是资产自描述契约。

## 现状统计（2026-11-13 run 实测）

- 原子检查点总数：1425（R01~R24 共 24 个规则文件组）
- 拆分来源：flow-handler 五段式流程规范 584 条（implementation-reverse，从现有实现反推）+ legacy-prd 841 条（reference-prd，正向产品规则）
- 适用性实测：一次完整对照中 464 条判定不适用（na）、961 条适用，检查完成率 955/961，通过率 470/961
