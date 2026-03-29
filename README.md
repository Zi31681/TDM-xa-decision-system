# 基于TDM的直接Xa因子抑制剂围手术期手术时机智能决策系统

**TDM-Guided Direct Xa Inhibitor Perioperative Decision Support System**

> ⚠️ 本系统为研究性原型，仅供学术研究参考，不可替代临床判断。

## 功能概述

为临床医生和药师提供围手术期抗Xa因子抑制剂（利伐沙班、阿哌沙班、艾多沙班）停药决策支持，结合：

- **群体药动学模型 (PopPK)** — 基于患者个体参数预测血药浓度
- **人群PK差异校正** — 中国/日本/亚洲人群PopPK参数校正，文献溯源
- **规则引擎** — 基于EHRA 2021、PAUSE、ISTH SSC等国际指南的确定性规则
- **药物相互作用 (DDI)** — 浓度校正因子与围手术期决策影响评估
- **肝/肾功能禁忌拦截** — 药物特异性安全拦截，含文献证据
- **AI深度分析** — 支持Anthropic/OpenRouter API或离线智能模拟
- **手术出血风险分级** — ISTH/EHRA四级分类，含详细手术类型列表与PAUSE临床数据

## 技术架构

- 纯前端单HTML文件，无需服务器
- React 18 + Babel（浏览器端编译）
- 零外部依赖部署

## 证据来源

| 指南/研究 | 年份 | 核心贡献 |
|-----------|------|----------|
| EHRA Practical Guide | 2021 | Table 4停药时间表；Figure 6急诊决策树 |
| PAUSE Study | 2019 | 3007例前瞻性队列；<50ng/mL安全阈值 |
| ISTH SSC Guidance | 2019 | <30ng/mL残余抗凝极低定义 |
| ACCP Guideline | 2022 | 不推荐围手术期肝素桥接 (GRADE 1B) |
| ASRA 4th Edition | 2018 | 椎管内麻醉≥5个半衰期 |
| EACTS Guidelines | 2024 | 心脏外科DOACs管理 |
| THANZ Guidelines | 2025 | 逆转剂推荐策略 |

### PopPK人群差异文献

- Zhang F, et al. *Clin Pharmacokinet*. 2022;61:881-893 (中国利伐沙班多中心PPK)
- Liu XQ, et al. *Acta Pharmacol Sin*. 2022;43:2723-2734 (中国利伐沙班PK/PD)
- Liu XQ, et al. *Pharmaceutics*. 2023;15(2):588 (亚洲vs欧美系统综述)
- Yamahira N, et al. *Clin Pharmacol Drug Dev*. 2018;7(8):810-817 (日本阿哌沙班)
- Chao TF, et al. *J Am Coll Cardiol*. 2019;73(20):2541-2550 (ENGAGE亚洲亚组)

## 部署

本项目通过 GitHub Pages 部署。访问地址：

`https://<your-username>.github.io/tdm-xa-decision-system/`

## 本地使用

直接用浏览器打开 `index.html` 即可运行，无需安装任何依赖。

## 许可

本项目仅供学术研究使用。

---

*中国药师协会第九届药学服务创新大赛 · A类（AI+药学）*
