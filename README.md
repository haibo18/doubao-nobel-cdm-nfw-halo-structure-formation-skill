# 冷暗物质宇宙结构形成与 NFW 暗晕通用剖面：White–Rees、DEFW、Navarro–Frenk–White 一脉的数值宇宙学

- 日期 / date: 2026-12-13 23:10 (Asia/Shanghai)
- 学科 / field: Physics（诺贝尔物理学奖轨道，宇宙学 / 结构形成 / 数值 N-body 模拟）
- 状态 / status: Open — 形式化表述占位，未证明 / formal statement placeholder, NOT proved

> 诚实边界：本仓库把「本年度有望获得诺贝尔奖」作为基于公开热度与影响力的选题判断，**不构成获奖预测**，也不代表原创科研成果。云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过，`sorry` 不代表已完成证明。

## 研究背景

现代宇宙学标准模型（ΛCDM）认为，宇宙早期近乎均匀的微小高斯密度涨落在引力作用下随时间增长，经层级成团（hierarchical clustering）形成暗物质晕（dark-matter halo），普通重子气体在晕中心冷却、凝聚而形成星系。把这一图景从定性猜想推进为可与观测定量比较的数值框架，并给出被广泛使用的暗晕密度剖面，是本课题三位代表学者——Simon D. M. White、Carlos S. Frenk、Julio F. Navarro——及其合作者的核心贡献。

**人物与任职：**

- **Simon D. M. White**（1951-09-30 生于英国肯特郡阿什福德 Ashford）：剑桥大学数学学士（1972）、多伦多大学天文学硕士（1974）、剑桥大学博士（1977）；先后在 UC Berkeley、亚利桑那大学、剑桥任职，1994 年起任德国加兴马普天体物理研究所（MPA Garching）主任，是世界被引最高的天体物理学家之一（Google Scholar h-index 逾 200）。
- **Carlos S. Frenk**（1951-10-27 生于墨西哥城，墨西哥—英国宇宙学家，CBE、FRS）：墨西哥国立自治大学（UNAM）理论物理学士、剑桥大学博士（1981，导师 Bernard Jones）；1985 年加入英国杜伦大学，2001 年起任 Ogden 基础物理学教授，是杜伦计算宇宙学研究所（ICC）创始人与前主任。
- **Julio F. Navarro**（1962-10-12 生于阿根廷圣地亚哥-德尔埃斯特罗）：阿根廷科尔多瓦国立大学学士（1986）、博士（1989）；先后在哈佛—史密森天体物理中心、剑桥、杜伦、亚利桑那 Steward 天文台做博后，1998 年起任加拿大维多利亚大学（University of Victoria）物理与天文学教授，加拿大皇家学会会士。

**里程碑论文与贡献：**

1. **星系形成于暗晕中心（Core condensation in heavy halos）**：White 与 Martin Rees，《Monthly Notices of the Royal Astronomical Society》183, 1978, 341–358。首次提出星系可理解为气体在延展暗物质晕中心冷却、凝聚而成的产物，确立「暗晕—星系」两级结构的标准图像，是后续所有星系形成模型的概念起点。
2. **DEFW 五篇里程碑论文（1985—1988）**：Marc Davis、George Efstathiou、Carlos Frenk、Simon White（合称 DEFW，绰号 Gang of Four）。1985 年《The Astrophysical Journal》发表《The evolution of large-scale structure in a universe dominated by cold dark matter》，首次用冷暗物质 N-body 模拟表明：在 CDM 主导下演化出的星系、星系团、纤维（filament）与空洞（void）分布与 CfA 红移巡天观测吻合，而中微子主导的热暗物质（hot dark matter）宇宙与观测不符。这一系列工作把数值模拟确立为宇宙学标准工具，并为冷暗物质作为宇宙主导物质形式提供关键证据。四人因此共享 **2011 年 Gruber 宇宙学奖**（表彰「开创性地使用数值模拟建模与解释宇宙大尺度物质分布」）。
3. **NFW 通用暗晕剖面（The Structure of Cold Dark Matter Halos）**：Navarro、Frenk、White，《The Astrophysical Journal》462, 1996, 563–575。对从矮星系晕到富星系团、跨越四个数量级质量的暗晕做高分辨率 N-body 重模拟，发现所有晕的球平均密度剖面可用一个「普适」函数在两个数量级半径内拟合：ρ(r) = ρ₀ / [(r/r_s)(1 + r/r_s)²]，内区为 r⁻¹ 尖核（cusp）、外区为 r⁻³，特征密度（等价于集中度 c）与晕质量强相关——小晕更致密，反映其在更高红移更早成团。
4. **层级成团中的通用密度剖面（A Universal Density Profile from Hierarchical Clustering）**：Navarro、Frenk、White，《The Astrophysical Journal》490, 1997, 493–508（DOI 10.1086/304888）。证明该剖面形状与晕质量、初始涨落谱及宇宙学参数无关，特征密度正比于晕组装时刻的宇宙平均密度，并给出基于 Press–Schechter 形式体系的解析计算步骤。NFW 剖面至今是星系与星系团暗物质分布最常用的模型。
5. **Millennium 模拟（Millennium Simulation, 2005）**：Volker Springel、Simon White、Adrian Jenkins、Carlos Frenk 等，《Nature》435, 2005, 629–636《Simulations of the formation, evolution and clustering of galaxies and quasars》。在超过 20 亿光年边长的盒子内追踪约 2000 万个星系与类星体的形成与成团，把 CDM 结构形成图景扩展到可与大型巡天（如 2dF、SDSS）定量对照的规模。

**需要划界：** 2019 年诺贝尔物理学奖授予 James Peebles（物理宇宙学的理论基础与暗物质存在的早期论证），本课题与其早期宇宙学理论相区别，聚焦 N-body 数值模拟、层级成团机制与暗晕剖面；2011 年物理学奖授予 Perlmutter、Riess、Schmidt（宇宙加速膨胀/暗能量），2026 年授予 Francis Halzen（IceCube 天体高能中微子），均不属本课题。三位学者迄今均未获诺贝尔物理学奖。

## 待解命题

本方向是一组数值宇宙学模型与密度剖面框架，而非单一可被数学证明的定理（仓库仅以 Lean 4 占位 stub 表示）：

> 层级成团形成的暗晕为何呈现与质量、宇宙学近乎无关的「普适」NFW 剖面？内区 r⁻¹ 尖核如何由重子反馈、潮汐作用与形成历史修改（矮星系观测的核化 cored 剖面与 NFW 尖核之争）？集中度—质量关系如何随宇宙学参数与组装历史变化，并如何用于约束宇宙学、检验暗物质粒子性质？

可进一步考察的子问题：NFW 与 Einasto 剖面、Dehnen 等模型的适用范围与观测判据；重子冷却、恒星反馈与 AGN 反馈对暗晕中心剖面的修改（core-cusp 问题）；集中度—质量—红移关系及其对 ΛCDM 参数的约束；半解析星系模型与流体动力学模拟对 NFW 骨架的细化；NFW 剖面在引力透镜、星系旋转曲线与星系团 X 射线/弱引力透镜观测中的应用与系统误差。

## 预期贡献

- 记录一条把宇宙结构形成从定性猜想推进为可定量数值模拟的研究线：White–Rees 1978 两级结构、DEFW 1985—1988 首个 CDM N-body 模拟、NFW 1996/1997 通用剖面、Millennium 2005 大尺度巡天对照。
- 与 2019 年 Peebles 物理宇宙学理论、2011 暗能量、2026 IceCube 明确划界，聚焦数值 N-body 结构形成与暗晕剖面。
- 提供来源可追溯至 ApJ 原文（ADS/Rutgers PDF）、Gruber 基金会授奖页、MPA、杜伦大学与维多利亚大学/IAC 官方页的事实档案，供后续核对卷期、页码与被引记录。

## 局限与风险

- 「有望获奖」是选题判断而非预测：White、Frenk、Navarro 迄今均未获诺贝尔物理学奖，本仓库不对任何未来获奖作断言，也未检索到正式诺奖提名记录。
- NFW 是经验拟合剖面而非从第一性原理导出，内区尖核与矮星系观测的 cored 剖面存在长期 core-cusp 争议，重子过程与数值分辨率可显著改变内区形状；`candidateStatement` 仅为占位 `True`，`sorry` 是开放目标，不构成论证完成。
- 集中度—质量关系的散度、模拟分辨率、软核长度与观测选择效应会影响拟合，不同模拟团队给出的剖面参数存在差异；数值模拟依赖所采用的宇宙学参数与初始条件。
- 卷期页码与作者单位以原文（MNRAS/ApJ/Nature）与 NASA ADS、Gruber 基金会、各机构官方页为准，转引前应核对原始论文。

## 关键资料 References

1. Navarro, J. F., Frenk, C. S. & White, S. D. M. (1996), The Structure of Cold Dark Matter Halos, *ApJ* 462: 563–575（Rutgers 存档 PDF，含密度剖面公式与摘要）：https://www.physics.rutgers.edu/grad/690/Navarro-Frenk-White-1996.pdf
2. Navarro, J. F., Frenk, C. S. & White, S. D. M. (1997), A Universal Density Profile from Hierarchical Clustering, *ApJ* 490: 493–508, DOI 10.1086/304888（NASA/ADS 官方记录）：https://ui.adsabs.harvard.edu/abs/1997ApJ...490..493N
3. 2011 Gruber Cosmology Prize 授奖页（DEFW：Davis, Efstathiou, Frenk, White，数值模拟与 CDM 大尺度结构）：https://gruber.yale.edu/press/2011-gruber-cosmology-prize-press-release
4. MPA Garching 2017 Shaw Prize 新闻（Simon White；White–Rees 1978、Millennium 2005）：https://www.mpa-garching.mpg.de/444980/news20170524
5. 杜伦大学 Frenk 获皇家学会 Rumford 奖章页（2021；CDM 创始人、2020 Dirac Medal、2020 Clarivate）：https://www.durham.ac.uk/research/current/research-news/carlos-frenk-royal-society-award/
6. IAC 维多利亚大学 Julio Navarro 学者页（NFW 共同作者、2015 Tory Medal、2020 Clarivate）：https://www.iac.es/en/mobility/prof-julio-navarro-uvic-canada
7. Leopoldina 院士页（Simon D. M. White；结构形成与 ΛCDM、2011 Gruber、2017 Shaw、2020 Clarivate）：https://www.leopoldina.org/en/members/member-list/detail/simon-d-m-white
8. 诺贝尔物理学奖名录（核对 2019 Peebles、2011 暗能量、2026 IceCube 等已获奖者，避免重复）：https://www.nobelprize.org/prizes/physics/

## 仓库结构

```
.
├── README.md        # 中文摘要（本文件）
├── README.en.md     # 逐条对齐的英文摘要
├── Topic.lean       # Lean 4 开放命题占位 stub（数值宇宙学框架，无单一可证定理）
├── lakefile.toml    # Lake 配置，lean_lib 名 NobelDaily
├── lean-toolchain   # leanprover/lean4:v4.37.0-rc1
├── .gitignore       # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md     # 0.1.0 初始条目（中英双语）
```

## 许可 / License

本仓库以 Apache-2.0 许可发布；内容为公开资料的调研整理，不主张对期刊论文或研究事实的版权。
