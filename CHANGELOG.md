# Changelog / 变更日志

本仓库遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/) 格式，版本号采用 [Semantic Versioning](https://semver.org/lang/zh-CN/)。

This repository follows the Keep a Changelog format and Semantic Versioning.

## [0.1.0] - 2026-12-16 (Asia/Shanghai)

### 新增 / Added
- 建立细胞骨架分子马达（肌球蛋白沿肌动蛋白丝、驱动蛋白沿微管的 ATP 依赖定向运动，以及反向胞质动力蛋白）诺奖轨道候选课题档案。
- Initial archive for the Nobel-track candidate on cytoskeletal molecular motors: ATP-driven myosin walking on actin filaments, kinesin walking on microtubules, and the opposite-direction cytoplasmic dynein.
- 中文 README.md 与英文 README.en.md 逐条对齐。
- Aligned Chinese README.md and English README.en.md.
- Lean 4 开放命题脚手架（Topic.lean，占位 candidateStatement，sorry 未证）。
- Lean 4 open-proposition scaffold (Topic.lean; placeholder candidateStatement; sorry, not proved).
- lakefile.toml、lean-toolchain（leanprover/lean4:v4.37.0-rc1）、.gitignore。
- lakefile.toml, lean-toolchain (leanprover/lean4:v4.37.0-rc1), .gitignore.

### 说明 / Notes
- 「有望获奖」是基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。
- The likely-laureate label is a public-heat/influence selection judgment, not an award prediction and not original research.
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；sorry 不代表已完成证明。
- The cloud has no Lean toolchain or Mathlib cache, so lake build is not guaranteed; sorry does not mean a completed proof.
