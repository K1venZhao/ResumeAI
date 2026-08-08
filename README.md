# ResumeAI — 多 Agent 智能简历优化系统

基于 **智谱大模型 + ChromaDB + BGE 嵌入** 的智能简历优化系统——上传简历和 JD，自动匹配岗位、多 Agent 优化、输出 .docx 简历 + ATS 报告。

## 功能

| 功能 | 说明 |
|------|------|
| 简历优化 | 上传 PDF → LLM 优化措辞、突出量化成果 |
| JD 岗位匹配 | ChromaDB + BGE 向量检索，自动匹配最适合你的 JD |
| ATS 评分 | 简历 vs JD → 匹配度打分 + 关键词缺失提醒 |
| 多 Agent 优化 | JD 解析 → 简历改写 → 真实性校验，防止 AI 编造经历 |
| 求职信生成 | 根据简历 + JD 自动生成个性化求职信 |
| 文档导出 | 优化简历（.docx）+ ATS 分析报告（.docx） |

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
- **智谱 GLM-4-Flash 有免费额度，建议关注消耗**

## 作者

- **Kiven Zhao** — [GitHub](https://github.com/K1venZhao)
- 求职方向：Agent 开发工程师 / 大模型应用开发
- 联系邮箱：yun91504484917@163.com

---

*本项目 Prompt 模板和 Streamlit 原型基于 [Opti-Resume](https://github.com/jamesjav/Opti-Resume)（MIT）*
