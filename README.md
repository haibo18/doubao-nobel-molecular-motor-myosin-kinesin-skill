# 细胞骨架分子马达：肌球蛋白沿肌动蛋白丝、驱动蛋白沿微管的 ATP 依赖定向运动（Spudich–Sheetz–Vale，2012 拉斯克基础医学奖）

- **日期 / Date**：2026-12-16 11:07（Asia/Shanghai）
- **学科 / Field**：生理学或医学（细胞骨架马达蛋白；肌球蛋白；驱动蛋白；轴突运输；体外运动重建测定）
- **状态 / Status**：Open — formal statement, NOT proved
- **许可 / License**：Apache-2.0

> 本仓库是「本年度有望获得诺贝尔奖」候选课题的调研档案，不是获奖预测，也不是原创科研成果。详见文末「诚实边界」。

## 一、研究背景

细胞内部不是一锅静止的浓汤，而是一套由蛋白轨道与蛋白发动机组成的运输网络。肌细胞能收缩、神经元能把物质从胞体沿长达一米的轴突送到末梢、细胞分裂时染色体被拉向两极、囊泡与线粒体被精准搬运——这些定向运动都由一类把 ATP 化学能转化为机械力的蛋白机器完成，即**细胞骨架分子马达（cytoskeletal motor proteins）**。它们沿两种蛋白纤维行走：**肌球蛋白（myosin）** 沿肌动蛋白丝（actin filament）运动，**驱动蛋白（kinesin）** 沿微管（microtubule）向正端运动，另有反向的**胞质动力蛋白（cytoplasmic dynein）** 沿微管向负端运动。

20 世纪 70—80 年代之前，肌肉收缩的分子机制（Hugh Huxley 等的横桥/摆动杠杆假说）已有雏形，但细胞内其他形式的定向运动——尤其是神经元轴突的快速运输——缺少可把马达蛋白分离出来做生化研究的实验手段：体系太复杂，既有肌肉纤维、纤毛、鞭毛的庞大生化背景，又无法直接观察单个分子。本仓以三位 2012 年拉斯克基础医学奖得主为主线：**James A. Spudich**（斯坦福大学医学院）、**Michael P. Sheetz**（哥伦比亚大学，兼新加坡国立大学机械生物学研究所）、**Ronald D. Vale**（加州大学旧金山分校 / HHMI，后任 HHMI Janelia 研究园执行主任）。他们在 1982—1986 年间分别建立了肌球蛋白与驱动蛋白的**体外运动重建（in vitro motility）测定**，把「肌肉收缩」与「轴突运输」这两类宏观细胞现象还原为纯化蛋白在载玻片上的可见运动，开创了分子马达与单分子生物学领域。

认可（非诺贝尔奖）：Spudich、Sheetz、Vale 共享 **2012 年阿尔伯特·拉斯克基础医学研究奖**，授词为「关于细胞骨架马达蛋白——在细胞内搬运货物、收缩肌肉并使细胞运动的机器——的发现」。Vale 另获 2019 年加拿大盖尔德纳国际生物医学奖，并与 Ian Gibbons 共享 2017 年邵逸夫生命科学与医学奖（表彰动力蛋白 dynein 工作，非三人分子马达奖，见归属划界）。三人均迄今未获诺贝尔生理学或医学奖。

## 二、里程碑贡献（已核实，含归属划界）

1. **肌肉收缩横桥模型的背景（1954—1969，归属 Hugh Huxley 等，非本奖）**：A. F. Huxley 与 Niedergerke、H. E. Huxley 与 Hanson 在 Nature 1954 年报道收缩时肌纤维条纹结构变化；H. E. Huxley 在 Science 164:1356–1365（1969）系统提出横桥摆动/杠杆臂假说。这是领域源头，非 Spudich/Sheetz/Vale 贡献。
2. **首个定量体外肌球蛋白运动测定（1983，Sheetz & Spudich）**：Sheetz 于 1982 年休假到 Spudich 实验室，用粗制重酶解肌球蛋白包被荧光微珠，直接观察到微珠在剥离的轮藻（Nitella）肌动蛋白电缆上以 ATP 依赖方式运动，发表于 Nature 303:31–35（1983）。这是第一个定量的分子马达体外运动测定，把不可见的肌肉生化反应变成显微镜下可计数的运动。
3. **纯化蛋白重建肌球蛋白—肌动蛋白运动（1985，Spudich, Kron, Sheetz）**：Spudich、Kron 与 Sheetz 在 Nature 315:584–586（1985）用纯化的肌球蛋白与纯化肌动蛋白重组，证明单个肌球蛋白即可沿定向肌动蛋白丝运动，速度与肌肉收缩相当；随后 Kron 与 Spudich 在 PNAS 83:6272–6276（1986）建立沿用至今的荧光肌动蛋白丝在固定肌球蛋白表面滑行的标准测定；Toyoshima 等在 Nature 328:536–539（1987）证明肌球蛋白 S1 亚片段（头部）单独即可推动肌动蛋白丝。
4. **枪乌贼巨轴突与微管轨道发现（1983—1985，Woods Hole MBL 协作组）**：Vale（时任 Stanford 神经科学博士生，导师 Eric Shooter）与 Sheetz 原以为轴突运输由肌动球蛋白驱动，1983 年因厄尔尼诺使加州 Monterey 无枪乌贼，转赴马萨诸塞 Woods Hole 的海洋生物学实验室（MBL），与 NIH 的 Bruce Schnapp、Tom Reese 合作。Schnapp 与 Reese 用光镜结合电镜证明轴突器官体沿微管（而非肌动蛋白丝）双向运输；Vale 偶然发现胞质可溶性马达蛋白可贴附玻璃并推动微管滑行，由此得到体外重建检测。
5. **鉴定驱动蛋白 kinesin（1985，Vale, Reese, Sheetz）**：Vale、Reese 与 Sheetz 在 Cell 42(1):39–50（1985）从枪乌贼轴突与牛脑中纯化出一种全新的力生成蛋白，依希腊语「运动（kinein）」命名为 **kinesin（驱动蛋白）**，证明单个该蛋白以 ATP 依赖方式沿微管单向（向正端、即向神经末梢）推动运输。同年系列五篇 Cell 论文（含 Vale, Schnapp, Mitchison, Steuer, Reese, Sheetz, Cell 43(3):623–632）证明反向（向胞体）运动由另一种马达承担。
6. **反向马达即胞质动力蛋白（1987，归属 Richard Vallee 组）**：Paschal 与 Vallee 在 Nature 330:181–183（1987）用 MAP1C 鉴定出反向马达为胞质动力蛋白 dynein（由 Ian Gibbons 1965 年首次发现）。此段非三位获奖者贡献。
7. **单分子运动测定与纳米步测（1988—1994）**：Gelles、Schnapp、Sheetz 在 Nature 331:450–453（1988）以纳米级精度追踪 kinesin 驱动运动；Howard、Hudspeth 与 Vale 在 Nature 342:154–158 实现单个 kinesin 分子的运动测定；Svoboda、Schmidt、Schnapp、Block 在 Nature 365:721–727（1993）用光镊干涉术直接观察 kinesin 每步约 8 nm 的步进；Finer、Simmons、Spudich 在 Nature 368:113–119（1994）测得单个肌球蛋白的皮牛级力与纳米级步长，开创单分子力学。
8. **驱动蛋白马达域晶体结构与肌球蛋白同源（1996，Vale/Fletterick 组）**：Kull、Sablin、Lau、Fletterick、Vale 在 Nature 380:550–555（1996，DOI 10.1038/380550a0，PMID 8606779）解析 kinesin 马达域晶体结构，意外发现其催化结构域与肌球蛋白结构相似（尽管一级序列同源性很低），确立两类马达共享的 ATP 水解—构象变化—行走原理；Rice 等在 Nature 402:778–784（1999）给出 kinesin 驱动运动的结构变化；Vale 与 Milligan 在 Science 288:88–95（2000）综述分子马达工作原理。

## 三、待解命题（开放，NOT proved）

本仓库的 `Topic.lean` 仅放置占位命题 `candidateStatement : Prop := True`，并以 `sorry` 标记为开放目标。可被形式化刻画的方向包括：把马达蛋白沿极性纤维的单向行走抽象为在一维有向轨道上由 ATP 水解驱动的随机/定向步进模型，把「单个马达持续结合不脱落（processivity，持续推进）」与「步长—力—ATP 速率关系」转写为可验证的力学—化学耦合条件；以及肌球蛋白（actin 轨道）与驱动蛋白（microtubule 轨道）在方向性、持续推进性上的对比。但这些均属待完成的严格建模与证明，云端不做编译验证。

## 四、预期贡献

- 为细胞骨架马达提供可追溯文献、可供后续形式化的档案入口，串联「横桥假说—肌球蛋白体外重建—枪乌贼轴突—kinesin 鉴定—单分子步测—晶体结构同源」的发现链条，并诚实区分 Huxley 背景、三位获奖者、Vallee 动力蛋白、Gibbons dynein 各线贡献。
- 帮助理解：为什么肌肉收缩与神经长途运输是同一类「蛋白发动机在蛋白轨道上行走」的原理，单分子力学如何把生物化学推进到皮牛—纳米尺度。
- 为细胞生物学、单分子生物物理与转化药理教学和文献综述提供事实索引。

## 五、局限与风险

- 分子马达是多实验室、跨年代累积建立的领域：肌肉横桥模型（Huxley）、肌球蛋白体外重建（Spudich/Sheetz）、kinesin 鉴定（Vale/Sheetz/Reese）、反向 dynein（Vallee/Gibbons）分属不同作者与年代，诺奖若授予难以简单归并到单一得主，是否拆分及归属存在不确定性。
- 「有望获诺奖」仅为基于公开高被引、拉斯克奖背书与长期影响力的选题判断；三位得主迄今均未获诺贝尔生理学或医学奖，提名过程保密，不存在公开可核实的正式提名记录。
- 2012 拉斯克奖距今已十余年未跟进诺奖，领域内后起的单分子光学、冷冻电镜结构与疾病靶向研究更受关注，本选题热度相对稳定而非新近爆发。
- 马达家族庞大（人类有数十种肌球蛋白与约 45 种 kinesin），机制细节各异；临床转化（心衰、ALS、神经病变、癌症）多在早期或有限获益，靶点选择性与长期安全性待评估。
- 本方向横跨细胞生物学、生物物理与结构生物学，与化学奖、物理奖边界模糊。

## 六、关键资料 References

1. Sheetz M. P., Spudich J. A. *Movement of myosin-coated fluorescent beads on actin cables in vitro.* Nature 303:31–35 (1983).
2. Spudich J. A., Kron S. J., Sheetz M. P. *Movement of myosin-coated beads on oriented filaments reconstituted from purified actin.* Nature 315:584–586 (1985).
3. Vale R. D., Reese T. S., Sheetz M. P. *Identification of a novel force-generating protein, kinesin, involved in microtubule-based motility.* Cell 42(1):39–50 (1985).
4. Vale R. D., Schnapp B. J., Mitchison T., Steuer E., Reese T. S., Sheetz M. P. *Different axoplasmic proteins generate movement in opposite directions along microtubules in vitro.* Cell 43(3):623–632 (1985).
5. Howard J., Hudspeth A. J., Vale R. D. *Movement of microtubules by single kinesin molecules.* Nature 342:154–158 (late-1980s).
6. Gelles J., Schnapp B. J., Sheetz M. P. *Tracking kinesin-driven movements with nanometre-scale precision.* Nature 331:450–453 (1988).
7. Svoboda K., Schmidt C. F., Schnapp B. J., Block S. M. *Direct observation of kinesin stepping by optical trapping interferometry.* Nature 365:721–727 (1993).
8. Finer J. T., Simmons R. M., Spudich J. A. *Single myosin molecule mechanics: piconewton forces and nanometre steps.* Nature 368:113–119 (1994).
9. Kull F. J., Sablin E. P., Lau R., Fletterick R. J., Vale R. D. *Crystal structure of the kinesin motor domain reveals a structural similarity to myosin.* Nature 380:550–555 (1996), DOI 10.1038/380550a0, PMID 8606779.
10. Rice S. et al. *A structural change in the kinesin motor protein that drives motility.* Nature 402:778–784 (1999)；Vale R. D., Milligan R. A. *The way things move: looking under the hood of molecular motor proteins.* Science 288:88–95 (2000).
11. Paschal B. M., Vallee R. B. *Retrograde transport by the microtubule-associated protein MAP 1C (cytoplasmic dynein).* Nature 330:181–183 (1987).
12. 2012 拉斯克基础医学奖官方页（Motor proteins that contract muscles and enable cell movements）：https://laskerfoundation.org/winners/motor-proteins-that-contract-muscles-and-enable-cell-movements/
13. MBL 2012 新闻（Sheetz/Spudich/Vale 与 Woods Hole 协作史）：https://www.mbl.edu/news/mbl-and-stanford-scientists-receive-2012-lasker-award-basic-medical-research
14. UCSF 2012 Ron Vale 获奖新闻：https://www.ucsf.edu/news/2012/09/98695/ucsf-cell-biologist-ron-vale-receives-2012-lasker-award
15. JCI 2012 评述《Molecules in motion》：https://www.jci.org/articles/view/66361
16. Nature Cell Biology 2012 社论《The Lasker Awards: motors take centre stage》：https://www.nature.com/articles/ncb2618.pdf
17. Cell 2012《Behind the Movement》（Vale 自述与领域史）：https://www.cell.com/fulltext/S0092-8674(12)01064-1
18. 诺贝尔生理学或医学奖名录（核查未获奖记录）：https://www.nobelprize.org/prizes/medicine/all/

## 七、仓库结构

```
doubao-nobel-molecular-motor-myosin-kinesin-skill/
├── README.md          # 中文摘要（本文件）
├── README.en.md       # 英文摘要，与中文章节逐条对齐
├── Topic.lean         # Lean 4 开放命题占位（namespace NobelDaily；sorry 未证）
├── lakefile.toml     # Lake 配置，defaultTargets 与 lean_lib 名为 NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md      # 0.1.0 初始条目（中英双语）
```

## 八、诚实边界

- 「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**。三位得主迄今未获诺贝尔生理学或医学奖，提名保密，无公开可核实正式提名。
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`Topic.lean` 中 `sorry` 不代表已完成证明，`candidateStatement : Prop := True` 仅为占位。
- 本档案依据公开论文、拉斯克官方材料与机构新闻客观记录，不代表对任何个人或奖项的立场。

## 许可

Apache-2.0 License。
