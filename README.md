# LangChain RAG 藜麦知识问答示例

这是一个基于 LangChain 的 RAG（Retrieval-Augmented Generation，检索增强生成）入门项目。项目以 `藜麦.txt` 作为本地知识库，通过文本切分、向量化、Chroma 向量检索和大模型问答，实现一个面向藜麦种植知识的简单问答流程。

`assets/` 目录下包含 LangChain 实现 RAG 的参考 PDF，可作为理解项目实现思路的学习资料。

## 适合人群

- 正在学习 LangChain、RAG、向量数据库的初学者
- 想了解“本地文档 + 大模型问答”基本流程的开发者
- 需要一个中文农业知识问答 Demo 的学习者
- 想测试百度千帆 ModelBuilder / OpenAI 兼容接口调用方式的用户

## 项目内容

项目主流程位于 `rag.py`：

1. 使用 `TextLoader` 加载本地文本 `藜麦.txt`
2. 使用 `RecursiveCharacterTextSplitter` 将文本切分为小片段
3. 使用 `moka-ai/m3e-small` 生成中文文本向量
4. 使用 Chroma 构建向量库并执行相似度检索
5. 使用 `ConversationalRetrievalChain` 将检索结果交给大模型生成答案
6. 通过百度千帆 OpenAI 兼容接口调用 `deepseek-v3`

当前示例问题：

```python
result = qa.invoke({"question": "藜一般在几月播种？"})
```

## 技术栈

- Python
- LangChain
- langchain-community
- langchain-openai
- ChromaDB
- sentence-transformers
- Hugging Face Transformers
- moka-ai/m3e-small 中文向量模型
- 百度千帆 ModelBuilder OpenAI 兼容接口
- DeepSeek V3

## 目录结构

```text
.
├── assets/
│   ├── 12. LangChain实现RAG.pdf
│   └── LangChain实现RAG（langchain v1.0）.pdf
├── rag.py
├── requirements.txt
├── 藜麦.txt
└── README.md
```

运行后会生成 `chroma_db/`，这是本地 Chroma 向量库目录，属于运行产物，不建议提交到 GitHub。

## 环境要求

- Python 3.10 或更高版本
- 可访问 Hugging Face 或已提前缓存 `moka-ai/m3e-small` 模型
- 百度千帆 ModelBuilder API Key
- 对应千帆应用已开通 `deepseek-v3` 调用权限

## 本地部署

### 1. 克隆项目

```bash
git clone <your-repo-url>
cd langchain-rag-quinoa
```

### 2. 创建虚拟环境

Windows PowerShell：

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS / Linux：

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. 安装依赖

```bash
pip install -r requirements.txt
```

如果 Hugging Face 下载较慢，可以提前配置镜像源或使用本地模型路径。

### 4. 配置千帆 API Key

Windows PowerShell：

```powershell
$env:QIANFAN_API_KEY="你的千帆API Key"
```

macOS / Linux：

```bash
export QIANFAN_API_KEY="你的千帆API Key"
```

注意：该 API Key 所属的千帆应用需要有 `deepseek-v3` 的调用权限，否则可能出现：

```text
openai.AuthenticationError: invalid_appId
No permission to use the appId
```

### 5. 运行项目

```bash
python rag.py
```

程序会先打印向量检索结果，再打印最终问答结果。

## 常见问题

### 1. 检索结果重复

如果多次运行脚本并把数据写入同一个 `chroma_db/`，可能会出现重复向量数据，导致检索结果被重复片段占满。

处理方式：

```powershell
Remove-Item -Recurse -Force .\chroma_db
```

然后重新运行：

```powershell
python .\rag.py
```

### 2. Hugging Face 模型下载失败

项目默认使用：

```python
model_name="moka-ai/m3e-small"
```

首次运行会从 Hugging Face 下载模型。如果网络不可用，可以改成本地模型目录，例如：

```python
model_name="./models/m3e-small"
```

### 3. LangChainDeprecationWarning

运行时可能看到 LangChain 的弃用警告，例如 `HuggingFaceBgeEmbeddings` 或 `ConversationBufferMemory`。这些警告不会阻止当前示例运行，但后续升级 LangChain 时建议迁移到新版接口。

## 可扩展方向

- 将 `藜麦.txt` 替换为自己的行业资料
- 接入 PDF、Markdown、网页等多种文档加载器
- 增加 Streamlit、FastAPI 或 Gradio 前端
- 使用持久化向量库加载逻辑，避免重复入库
- 调整 `chunk_size`、`chunk_overlap` 和 `retriever` 的 `k` 值优化检索质量
- 更换为其他 OpenAI 兼容模型或本地大模型

## 免责声明

本项目用于 RAG 技术学习和演示。藜麦种植相关回答依赖本地文本资料和模型生成结果，不应直接替代专业农技指导。
