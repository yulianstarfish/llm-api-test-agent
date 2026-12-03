# LLM 驱动的接口测试用例自动生成系统

**粘贴一份接口文档，自动产出可执行的 pytest 测试用例、测试报告和失败归因。**

面向接口测试中「用例靠人工逐条写、重复劳动多、容易漏测」的问题，把 *用例设计 → 脚本编写 → 执行 → 报告 → 失败分析* 这条链路用大语言模型串起来，并用对照实验量化它到底带来了多少收益。

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white">
  <img alt="pytest" src="https://img.shields.io/badge/pytest-automation-0A9EDC?logo=pytest&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-SUT-009688?logo=fastapi&logoColor=white">
  <img alt="LLM" src="https://img.shields.io/badge/LLM-DeepSeek-4B6BFB">
  <img alt="RAG" src="https://img.shields.io/badge/RAG-jieba%20%2B%20TF--IDF-8A2BE2">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-green">
</p>

---

## 它解决什么问题

接口测试的第一道工序是用例设计：测试工程师对着接口文档，按等价类、边界值、异常场景一条条推导，再手写成脚本。这一步耗时最久，也最依赖个人经验——新人容易只测「正常流程」，漏掉边界和异常。

本系统把这一步交给模型做，但**不是「让模型自由发挥」**，而是：

- 用 **RAG** 检索测试方法规范注入 Prompt，把「怎么设计用例」的知识显式给模型；
- 用 **严格 JSON schema + 三类用例约束** 保证输出能被程序消费；
- 用 **多层容错**（解析失败回灌重试、断言正则解析、保守降级）保证模型输出再不稳定，也不会生成跑不通的脚本；
- 用 **6 轮对照实验** 量化 RAG 到底有没有用，而不是假设它有用。

## 全链路

```mermaid
flowchart LR
    A[接口文档<br/>自然语言 / OpenAPI] --> B[文档解析<br/>doc_parser]
    B --> C[RAG 检索<br/>测试方法知识库 top-3]
    C --> D[用例生成<br/>LLM + 严格 JSON]
    D --> E[脚本生成<br/>JSON → pytest]
    E --> F[自动执行<br/>subprocess + pytest-html]
    F --> G[失败归因<br/>LLM 三分类]
    F --> H[HTML 测试报告]
    G --> I[Gradio 中文界面]
    H --> I
```

| 环节 | 模块 | 关键实现 |
|---|---|---|
| 文档解析 | `doc_parser.py` | OpenAPI 结构直接解析（不消耗 token）；自然语言文档交 LLM 转 JSON，失败回灌报错重试 ≤3 次 |
| RAG 检索 | `kb.py` | 4 篇测试方法文档按 Markdown 标题分块，超长段落二次切分（≤600 字）后合并碎块；jieba 分词 + BM25 式 TF-IDF 取 top-3；可切换 ChromaDB 向量检索 |
| 用例生成 | `case_generator.py` | 强制三类用例（等价类 / 边界值 / 异常场景）+ 严格 JSON schema + 断言书写规范 |
| 脚本生成 | `script_generator.py` | 用例渲染为 pytest 函数；**自然语言断言用正则解析为可执行断言**（等于/范围/大于/小于/非空五种模式），无法解析时保守降级为仅断言状态码 |
| 自动执行 | `executor.py` | 子进程调用 pytest，挂 `pytest-html` 出报告，正则回读通过/失败数 |
| 失败归因 | `analyzer.py` | 每条失败用例交 LLM 归为三类：**需求理解错误 / 接口缺陷 / 用例本身错误** |

> 设计原则：**宁可少断言，也不生成跑不通的代码。** 模型给的断言解析不出来时，降级为状态码断言并在报告中标注，保证脚本永远可执行。

## 实验设计与结果

为了让「有没有用」可衡量，预设 **10 个需求点** 与 **2 个植入缺陷**，在自建的 FastAPI 被测服务上做 RAG 开启 / 关闭各 3 轮、共 6 轮对照实验。

**被测对象**：`sut/demo_api.py`（FastAPI，端口 8001），故意保留 2 个缺陷——超长密码未校验长度上限、重复注册返回 200 而非 409。

| 条件 | 轮次 | 用例数 | JSON 一次解析成功 | 需求覆盖 | 检出缺陷 |
|---|---|---|---|---|---|
| RAG 开 | 1 | 14 | ✅ | 7/10 | 1 |
| RAG 开 | 2 | 14 | ✅ | 7/10 | 1 |
| RAG 开 | 3 | 14 | ✅ | 7/10 | 2 |
| RAG 关 | 1 | 14 | ✅ | 7/10 | 2 |
| RAG 关 | 2 | 14 | ✅ | 6/10 | 2 |
| RAG 关 | 3 | 14 | ✅ | 7/10 | 1 |
| **RAG 开（均值）** | | **14.0** | **3/3** | **7.0** | **1.33** |
| **RAG 关（均值）** | | **14.0** | **3/3** | **6.7** | **1.67** |

**结论（含反直觉的结果，如实记录）**：

1. **输出稳定性达标**：6/6 轮 JSON 一次解析成功，说明「schema 约束 + 三类用例限定」足够压制模型输出漂移。
2. **RAG 对覆盖率有轻微正向但不显著**：开启 7.0/10，关闭 6.7/10，差异来自 1 轮（RAG 关第 2 轮掉到 6/10）。开启后 3 轮全部稳定在 7/10，**价值在「稳定性」而非「更高」**。
3. **RAG 对缺陷检出没有正向作用**：开启 1.33 个/轮，关闭 1.67 个/轮，方向与直觉相反。推测原因是检索到的测试方法知识更偏向「系统化覆盖常规场景」，反而稀释了模型对「恶意输入」的注意力。
4. 因此本项目的技术选型结论是：**RAG 值得保留，但它的定位是「稳定输出下限」，不是「提升检出上限」**；要提升缺陷检出，更有效的方向是显式注入缺陷模式库（而非通用测试方法），这一点留作后续工作。

单次执行规模示例：生成 14 条用例（等价类 2 / 边界值 8 / 异常场景 4），执行结果 9 通过 / 5 失败，其中 5 条失败被自动归因。

## 快速开始

### 1. 安装依赖

```bash
pip install -r requirements.txt
```

### 2. 配置 API Key

复制 `.env.example` 为 `.env`，填入 DeepSeek API Key：

```bash
DEEPSEEK_API_KEY=sk-你的key
```

Key 从 [DeepSeek 开放平台](https://platform.deepseek.com) 获取。`.env` 已被 `.gitignore` 排除，不会进入版本库。

### 3. 启动被测服务（终端 A，保持运行）

```bash
python sut/demo_api.py
```

服务地址 `http://127.0.0.1:8001`。

### 4. 启动主系统（终端 B）

```bash
python app.py
```

浏览器打开 `http://127.0.0.1:7860`，在 Gradio 界面点「填入示例」→「① 生成用例」→「② 执行测试」→「③ 失败归因」。

### 5. 复现对照实验

```bash
python experiments/run_experiment.py
```

脚本会自动重启被测服务、按 RAG 开/关各跑 3 轮，结果追加写入 `experiments/results.csv`。

## 目录结构

```
.
├── config.py                 # 全局配置：模型参数、路径常量、从 .env 读取 Key
├── requirements.txt
├── .env.example              # 配置模板（不含真实 Key）
├── doc_parser.py             # 接口文档解析
├── kb.py                     # RAG 知识库：分块 + jieba/TF-IDF 检索
├── case_generator.py         # LLM 生成结构化用例（核心 Prompt 在此）
├── script_generator.py       # 用例 → pytest 脚本（含断言正则解析）
├── executor.py               # 子进程执行 pytest + 报告解析
├── analyzer.py               # 失败用例三分类归因
├── app.py                    # Gradio 中文界面
├── knowledge/                # RAG 语料：等价类 / 边界值 / 场景异常 / 缺陷案例
├── sut/
│   ├── demo_api.py           # 被测服务（含 2 个植入缺陷）
│   └── grape_api.py          # 被测服务（真实 YOLOv8 图像识别 API）
├── generated_tests/          # 生成产物：用例 JSON / pytest 脚本 / HTML 报告
└── experiments/
    ├── run_experiment.py     # 对照实验脚本
    └── results.csv           # 实验原始数据
```

## 技术选型与取舍

| 决策点 | 选择 | 理由 |
|---|---|---|
| 输出格式 | 严格 JSON schema | 自由文本无法被程序消费；schema 约束 + 重试后一次解析成功率 100% |
| 检索方式 | jieba + TF-IDF（默认） | 语料仅 4 篇文档，向量检索的召回优势不明显，TF-IDF 零依赖、可解释、可复现；ChromaDB 保留为可切换方案 |
| 断言处理 | 正则解析 + 保守降级 | 让模型直接生成 Python 代码不稳定；转成「自然语言断言 → 正则 → 断言代码」可收敛到 5 种固定模式 |
| 执行方式 | subprocess 调 pytest | 复用成熟测试框架的用例发现、fixture、报告生态，不自己造轮子 |
| 失败分析 | LLM 三分类 | 失败原因混杂「需求没讲清 / 接口真有 bug / 用例写错」，靠人工看日志难以规模化 |

## 已知限制

- 被测服务为自建示例，业务复杂度有限；真实项目中的鉴权、依赖服务、数据准备尚未覆盖。
- 断言解析目前支持 5 种模式，复杂的组合断言会被降级为状态码断言。
- 用例生成质量对接口文档的完整度敏感，文档缺少字段约束说明时覆盖率明显下降。
- 实验样本量小（6 轮、每轮 14 条用例），结论只能作为方向性参考，不足以做统计显著性判断。

## License

MIT
