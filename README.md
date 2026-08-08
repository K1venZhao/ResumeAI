# ResumeAI — 多 Agent 智能简历优化系统

基于 **智谱大模型 + FastAPI + ChromaDB** 的智能简历优化系统，集成 JD 知识库 RAG 匹配、三 Agent 流水线、ATS 分析报告导出。

> 本项目基于 [jamesjav/Opti-Resume](https://github.com/jamesjav/Opti-Resume) 二次开发，感谢原作者的开源贡献。

## 与原项目的区别

### 原项目自带能力（保留）

| 功能 | 说明 |
|------|------|
| 简历文本优化 | 上传 PDF 简历 → LLM 优化措辞、突出量化成果 |
| ATS 匹配度评分 | 简历 + JD → 匹配度打分 + 改进建议 |
| 要点量化改写 | 弱要点 → 强动词 + 量化成果（XYZ 公式） |
| 技能关键词提取 | 从 JD 中提取并分类技术栈 |
| 量化指标建议 | 为要点描述生成 5 个可量化指标 |
| 求职信生成 | 简历 + JD → 自动生成个性化求职信 |
| PDF 简历提取/导出 | PyPDF2 提取 + reportlab 中文 PDF 生成 |

### 二次开发新增功能

| 功能 | 说明 |
|------|------|
| **智谱大模型替换** | 将 OpenAI 硬编码替换为智谱 GLM-4-Flash，通过 OpenAI 兼容接口调用 |
| **FastAPI 后端化** | 剥离 Streamlit 前端，全部功能封装为 RESTful API |
| **JD 知识库 RAG** | 基于 ChromaDB + BGE 嵌入模型，批量存入 JD，自动匹配最适配岗位 |
| **多 Agent 流水线** | JD 解析 Agent → 简历优化 Agent → 真实性校验 Agent，禁止编造经历 |
| **docx 导出** | 优化后简历 + ATS 分析报告以 .docx 格式导出 |
| **Agent 循环限制** | max_turns=5 防止 Function Call 无限循环 |
| **统一密钥管理** | 所有密钥集中到 config.py，加入 .gitignore |

## 项目背景

求职者面对不同岗位需要反复修改简历，JD 中的关键词能否命中 ATS 筛选系统直接影响面试机会。传统方式需要人眼对比 JD 和简历，效率低且容易遗漏。

ResumeAI 将这个过程自动化：上传简历和一批 JD → 系统自动匹配最适配岗位 → 多 Agent 流水线优化简历 → 输出 .docx 优化版简历 + ATS 分析报告。

## 技术栈

| 层级 | 技术 |
|------|------|
| Web 框架 | FastAPI |
| 大模型 | 智谱 GLM-4-Flash（OpenAI 兼容接口） |
| 向量数据库 | ChromaDB |
| 嵌入模型 | BGE-base-zh-v1.5（本地运行） |
| 文档解析 | PyPDF2 + python-docx |
| PDF 生成 | reportlab |
| Prompt 管理 | 文本模板（继承自 Opti-Resume） |

## 架构说明

```
POST /api/optimize       → 简历优化
POST /api/ats-analysis   → ATS 评分
POST /api/skills-extract → 技能提取
POST /api/bullet-optimize → 要点优化
POST /api/metric-suggest → 指标建议
POST /api/cover-letter   → 求职信
─────────────────────────────
POST /api/jd/upload      → JD 入库 【新增】
POST /api/jd/match       → 岗位匹配 【新增】
POST /api/pipeline/optimize → 多Agent流水线 【新增】
```

## 项目目录

```
ResumeAI/
├── main_api.py               # FastAPI 入口（改造中）
├── app.py                    # Streamlit 入口（原项目，保留兼容）
├── config.py                 # 密钥配置（自建，不上传）
├── config.py.example         # 密钥配置模板
├── OptiResume/
│   ├── main.py               # 业务逻辑层
│   ├── llm.py                # 多 LLM 客户端
│   └── utils.py              # PDF 提取与生成
├── Prompts/                  # Prompt 模板（12 个，中英双语）
├── docs/jd/                  # JD 文本文件存放目录
├── model/                    # BGE 模型（需自行下载）
├── requirements.txt
├── .gitignore
└── README.md
```

## 安装步骤

### 1. 克隆项目

```bash
git clone https://github.com/K1venZhao/ResumeAI.git
cd ResumeAI
```

### 2. 创建虚拟环境

```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate
```

### 3. 安装依赖

```bash
pip install -r requirements.txt
```

### 4. 配置密钥

```bash
cp config.py.example config.py
```

编辑 `config.py`，填入智谱 API Key（从 https://open.bigmodel.cn/ 获取）。

### 5. 启动（当前版本为 Streamlit）

```bash
streamlit run app.py
```

FastAPI 版本正在开发中。

## 注意事项

- **config.py 包含密钥，已加入 .gitignore，请勿上传到 GitHub！**
- **原项目地址：https://github.com/jamesjav/Opti-Resume（MIT 协议）**
- **智谱 GLM-4-Flash 有免费额度，建议关注消耗**

## 作者

- **Kiven Zhao** — [GitHub](https://github.com/K1venZhao)
- 求职方向：Agent 开发工程师 / 大模型应用开发
- 联系邮箱：yun91504484917@163.com
