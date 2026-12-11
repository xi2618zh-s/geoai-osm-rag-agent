# GeoAI

**面向空间问题的 OSM RAG Agent：自然语言地点查询与有证据校验的服务覆盖分析**

[![Offline CI](https://github.com/xi2618zh-s/geoai-osm-rag-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/xi2618zh-s/geoai-osm-rag-agent/actions/workflows/ci.yml)
![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-0467DF)
![Ollama](https://img.shields.io/badge/Ollama-local%20LLM-000000)
![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-7EBC6F?logo=openstreetmap&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

[English](README.md) | 简体中文

**[▶ 查看在线分析](https://xi2618zh-s.github.io/geoai-osm-rag-agent/)** · [本地运行](docs/LOCAL_DEMO.md) · [架构](docs/ARCHITECTURE.md) · [案例说明](PORTFOLIO_CASE_STUDY.md)

大模型擅长理解空间问题，却不擅长可靠地做 GIS 计算。GeoAI 把两者分开：基于 OpenStreetMap 文档的检索决定“找什么”，由白名单内的确定性 GIS 工具按受约束的计划完成计算。最终报告中的每个数字都从执行证据重建，并附带地图、数据行和下载文件。

<p align="center">
  <img src="docs/assets/school_coverage.jpg" width="56%" alt="隆德学校覆盖分析">
  <img src="docs/assets/p5_workflow_result.png" width="40%" alt="自然语言 OSM 查询：隆德的咖啡馆或餐厅">
</p>
<p align="center"><sub>左：学校覆盖分析（公开网站）。右：自然语言 OSM 查询流程（本地）。</sub></p>

## 亮点

- **有依据的 OSM 检索：** 在 OSM 标签目录上的混合检索（词法 + 向量），在 205 条中英文查询上达到 **Recall@1 0.966 / MRR 0.980**。
- **有证据校验的分析：** 隆德学校覆盖场景通过 **13/13** 个冻结公开用例；找到 **11 个栅格、178 名 5–9 岁儿童**距最近学校超过 1 km。
- **受约束的规划：** 模型生成的空间计划在执行前接受检查，严格评测中公开任务 **136/160**、封存私有任务 **34/48** 通过。

## 工作原理

```mermaid
flowchart TD
    Q["用户问题"] --> O["OSM 地点查询"]
    Q --> S["覆盖分析问题<br/>（表单字段）"]
    O --> H["检索 OSM 标签文档<br/>+ 本地 LLM 选择标签"]
    H --> E["地理编码、裁剪 PBF、<br/>提取要素"]
    E --> M["地图 + GeoJSON + 查询轨迹"]
    S --> C["已校验的人口<br/>和学校数据"]
    C --> P["受约束的计划<br/>+ 静态检查"]
    P --> G["白名单 GIS 工具<br/>+ 输出校验"]
    G --> R["从证据重建报告：<br/>地图、表格、CSV / GeoJSON"]
```

1. **理解：** 地点查询先检索 OSM 标签文档，再由本地结构化模型有依据地选择标签，模型无法自行选择工具或文件。
2. **规划：** 覆盖分析问题转为受约束的计划，执行前检查数据、坐标系和参数。
3. **执行：** 白名单内的矢量工具在隔离的注册表中运行，并校验几何、坐标系和指标。
4. **报告：** 报告从执行证据重建，流畅的句子无法替代缺失的数字。

人口和公共交通适配器、六个矢量工具和受约束的会话编辑见[架构文档](docs/ARCHITECTURE.md)和 [ADR](docs/adr/)。

## 示例：隆德学校覆盖

*隆德周边哪些有人口的栅格距学校超过 1 km，且至少有 10 名 5–9 岁儿童？*

基于 453 个 SCB 人口栅格和 132 个 OSM 学校点，保存的分析找到 **11 个栅格、178 名儿童**。在[公开页面](https://xi2618zh-s.github.io/geoai-osm-rag-agent/)上可以切换图层、查看要素、阅读匹配的数据行，并下载 CSV 或 GeoJSON。证据保存在[分析记录](benchmarks/results/m12/m12a/formal_v1/scenario_report_m12a_A1.json)和[案例报告](benchmarks/results/m12/m12a/formal_v1/report.md)中。

## 评估

| 证据 | 结果 | 衡量内容 |
|---|---|---|
| [双语检索](benchmarks/results/m03/public_eval/m03_phase2_public_eval_v1/hybrid_metrics.json) | Recall@1 0.966；MRR 0.980 | OSM 标签目录上的 205 条公开中英文查询 |
| [学校场景](benchmarks/results/m12/m12a/formal_v1/report.md) | 13/13 个冻结公开用例 | 场景约定、失败处理、可复现性 |
| [空间规划器对比](benchmarks/results/m11c_v2/M11C_V2_FINAL_REPORT.md) | 公开 136/160；封存私有 34/48 | 对结果**和必需步骤**的严格评分 |

方法见[评测说明](docs/BENCHMARKS.md)，验收记录见[验证记录](docs/VERIFICATION.md)。

## 快速开始

需要 Python 3.10+。学校覆盖页面不需要 PBF、向量模型、Ollama 或网络，公开数据快照已包含在仓库中。

```bash
git clone https://github.com/xi2618zh-s/geoai-osm-rag-agent.git
cd geoai-osm-rag-agent
python -m venv .venv
.venv/bin/python -m pip install -r requirements-demo.txt   # Windows: .venv\Scripts\python
.venv/bin/python scripts/run_demo.py
```

打开 <http://127.0.0.1:8000/explore>，选择距离（最多 2,000 m）、年龄段（`0-4`、`5-9`、`10-14`、`15-19`）和最少儿童数，然后预览、运行并下载报告。静态网站构建和实时 OSM 查询见[英文版 README](README.md#quick-start) 和[本地运行指南](docs/LOCAL_DEMO.md)。

<details>
<summary><strong>局限性</strong></summary>

**学校分析的范围。** 它回答的是关于所含数据快照的一个有边界的问题。距离是栅格多边形到学校点的直线距离，不是步行路线。整个栅格都必须超出阈值，且包含边缘栅格，所以总数不等于隆德市人口。超过 2,000 m 的距离是上界。学校容量、类型和 OSM 完整性未知，同一所学校的不同 OSM 表示可能未合并。人口参考日期 2025-12-31；OSM 文件头时间戳 2025-12-14（原始提供方未核实）。

**评估。** 这些都是作者自建的小规模评估。学校场景的参考答案是同一作者的另一份独立实现，不是外部独立标注。去掉必需步骤检查后，动态规划器与校验配置得分相同；正式对比中没有触发重新规划，恢复能力来自单独的故障注入测试。复杂空间关系仍是弱项。公交分析使用站点缓冲区和班次频率，不做路径规划。

**部署。** 公开网站展示的是已保存的分析，新计算需要在本地运行。Pages 部署本身不代表测试通过，测试由离线 CI 负责。

</details>

## 致谢与许可

[案例说明](PORTFOLIO_CASE_STUDY.md)介绍了继承的原型、设计选择和证据。设计决策记录在 [ADR](docs/adr/) 中，冻结的评测协议见[评测文档](benchmarks/README.md)。

代码采用 [MIT 许可证](LICENSE)。数据保留各自的许可：SCB 人口和 Trafiklab/Samtrafiken GTFS 数据为 CC0 1.0；OSM 点数据为 ODbL 1.0，© OpenStreetMap 贡献者；OSM Wiki 文本及衍生知识为 CC BY-SA 2.0，署名见知识目录。合成数据和自建任务使用记录中的 CC0 条款。外部 PBF 和模型下载遵循各自提供方的条款。
