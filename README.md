# 中文 AI 实用工具合集（awesome-ai-tools-zh）

一份面向中文用户的开源 AI 工具清单：按使用场景分类，只收录**仍然存在、且在 2026 年仍有提交**的项目。

- 核查时间：2026-11-13（America/Los_Angeles）
- 核查方式：使用已连接的 GitHub 账号，通过官方仓库接口读取 `full_name`、`archived`、`pushed_at`、`stargazers_count` 和简介
- 收录标准：公开仓库、未被 archive、2026 年内有过推送；优先选仍在维护的实用工具，不收录明显刷星、已停止维护或无法核实的项目
- Star 数会变，下表数字以核查当日接口为准，仅作量级参考

**每日更新：** 随日常资讯同步增补或淘汰项目（连续数月无实质提交、迁址或 archive 的项目会移出）。

**每日 AI 资讯：「财宝ai资讯（AI直冲）」https://www.aizc.club/blog**

本站近期教程：

- [ChatGPT Go 和 Plus 怎么选？按使用场景看差别](https://www.aizc.club/blog/chatgpt-go-vs-plus)
- [Claude Pro 和 Max 适合谁？前端开发能力和封号风险](https://www.aizc.club/blog/claude-pro-vs-max-frontend)
- [VPS 和家宽 IP 怎么用？从连接到排查的入门指南](https://www.aizc.club/blog/vps-and-residential-ip-guide)

---

## 目录

- [编程助手](#编程助手)
- [Agent 框架](#agent-框架)
- [本地大模型](#本地大模型)
- [RAG / 知识库](#rag--知识库)
- [图像 / 视频 / 文档识别](#图像--视频--文档识别)
- [语音](#语音)
- [效率工具](#效率工具)

## 编程助手

- [openai/codex](https://github.com/openai/codex) — OpenAI 的终端编程助手（Codex），可在仓库里读代码、改文件并执行任务。
- [cline/cline](https://github.com/cline/cline) — 可在 IDE、CLI 或 SDK 中使用的自主编程助手。
- [continuedev/continue](https://github.com/continuedev/continue) — 开源编程助手，可接入多种模型，用在常见编辑器里。
- [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) — 开源的 AI 软件开发助手，适合较完整的改项目流程。
- [aaif-goose/goose](https://github.com/aaif-goose/goose) — 开源、可扩展的 AI 助手，除补全外也能安装、执行、修改和测试；接口查询时由旧地址 `block/goose` 转到此仓库。
- [browser-use/browser-use](https://github.com/browser-use/browser-use) — 让 AI 代理操作浏览器的开源 Python 库。
- [openai/codex-security](https://github.com/openai/codex-security) — OpenAI 开源的代码安全扫描 CLI 与 TypeScript SDK，可扫描仓库、验证漏洞、生成补丁和 SECURITY.md。
- [GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src) — Chrome 团队维护的编码 Agent 技能包，让 AI 写前端时优先用现代 Web 原生能力。
- [alibaba/open-code-review](https://github.com/alibaba/open-code-review) — 阿里开源的 AI 代码审查工具：读 Git diff，用可配置大模型给出行级评审，也可委托给 Claude Code、Codex 等宿主 Agent。
- [backnotprop/plannotator](https://github.com/backnotprop/plannotator) — 本地浏览器审阅界面：批注编程 Agent 的计划、diff/PR 和文档，一键把反馈发回 Agent。
- [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) — Chrome 官方 MCP 服务器和 CLI：让 Claude Code、Cursor、Codex 等编程 Agent 控制真实 Chrome，读控制台、抓网络请求、截图、录性能 trace。
- [Tencent/LoopForge](https://github.com/Tencent/LoopForge) — 腾讯开源的自托管编程 Agent 交付工作台：在 Docker 沙箱里调度 Claude Code、Codex 等多种 CLI，按 SOP 交付 PR，关键节点人工审批。
- [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) — 配合 Stitch MCP 的 Agent Skills，可在 Claude Code、Cursor、Antigravity、Gemini CLI 等助手里生成和落地界面。
- [cursor/plugins](https://github.com/cursor/plugins) — Cursor 官方插件规范与正式插件仓库，可在 Customize / Marketplace 安装。
- [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) — 给编程智能体用的编辑级示意图技能，可从自然语言或 draw.io / Mermaid 等源文件出图。
- [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) — 开源 CI/CD 可靠性代理，读取失败构建并给出供审查的修复；目前为 Public Alpha。
- [pingdotgg/t3code](https://github.com/pingdotgg/t3code) — 在自己的电脑上驱动已登录的 Claude Code、Codex 等，并用桌面/网页/手机控制；MIT。
- [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) — 给智能体用的浏览器命令行，先 snapshot 再对元素引用操作；Apache-2.0。
- [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) — 先记录原程序行为，再让编程助手一段段改写成 Rust 并对照记录；MIT。
- [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) — 给编程助手做跨会话记忆，默认写在本机 ~/.claude-mem；Apache-2.0。
- [stablyai/orca](https://github.com/stablyai/orca) — 开源代理编排工具，可用自己已有的 Claude Code、Codex 等订阅，在桌面、手机和远程环境里跑一组机器人；MIT。
- [DIYgod/pinky](https://github.com/DIYgod/pinky) — 在人在回路的前提下，让编程代理操作你自己的 iPhone 或安卓手机；Apache-2.0。
- [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) — 把现有软件包成可供智能体调用的命令行，并提供 CLI-Hub 注册表；Apache-2.0。
- [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot) — 用本机已有的 Claude、Codex 或 Grok 命令行，在本地聊天界面里管理一队代理；Apache-2.0。
- [NVIDIA/skills](https://github.com/NVIDIA/skills) — 英伟达官方核实过的智能体技能和插件，可接到常见编程助手以调用 CUDA-X、cuOpt 等工作流；Apache-2.0 与 CC-BY-4.0。

## Agent 框架

- [langchain-ai/langchain](https://github.com/langchain-ai/langchain) — 广泛使用的 LLM 应用与智能体工程框架。
- [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) — 在 LangChain 生态中编排可恢复、带状态的智能体。
- [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) — 多角色、多智能体协作框架。
- [microsoft/autogen](https://github.com/microsoft/autogen) — 微软的智能体编程框架，适合多代理对话与协作。
- [openai/openai-agents-python](https://github.com/openai/openai-agents-python) — OpenAI 官方的轻量多代理工作流框架。
- [pydantic/pydantic-ai](https://github.com/pydantic/pydantic-ai) — 以 Pydantic 类型为基础的 Python AI 智能体框架。
- [huggingface/smolagents](https://github.com/huggingface/smolagents) — Hugging Face 的轻量智能体库，强调用代码完成推理步骤。
- [NVIDIA/SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) — 英伟达开源的 Agent Skill 评测框架：可先做无需 API Key 的静态质量检查，再按需做去重和带沙箱的实测。
- [google-research/paper-orchestra](https://github.com/google-research/paper-orchestra) — Google Cloud AI Research 开源的多智能体框架：把研究想法和实验记录整理成可投稿的 LaTeX 论文。
- [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents) — LangChain 开源的长任务智能体挽具，默认带子代理、文件系统、上下文管理和人在回路，建立在 LangGraph 之上；MIT。
- [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui) — 开源协议 AG-UI：用双向事件流让智能体直接连到应用界面，不必为每个前端单独接线；MIT。
- [ai-openshell/openshell](https://github.com/ai-openshell/openshell) — 面向自主智能体的开源运行时，在沙箱外执行文件、系统调用和网络策略；现为 CNCF 沙箱项目，Apache-2.0。

## 本地大模型

- [ollama/ollama](https://github.com/ollama/ollama) — 在本地一键拉取并运行开源大模型的工具。
- [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) — 用 C/C++ 在消费级设备上做 LLM 推理的经典项目。
- [vllm-project/vllm](https://github.com/vllm-project/vllm) — 高吞吐、省显存的大模型推理与服务引擎。
- [sgl-project/sglang](https://github.com/sgl-project/sglang) — 面向大语言模型和多模态模型的高性能服务框架。
- [huggingface/transformers](https://github.com/huggingface/transformers) — Hugging Face 的模型定义与调用框架，覆盖大量主流模型。
- [unslothai/unsloth](https://github.com/unslothai/unsloth) — 侧重本地运行与训练大模型、扩散模型的工具（含 GGUF 等格式支持）。
- [jingyaogong/minimind](https://github.com/jingyaogong/minimind) — 从零训练约 64M 超小语言模型，官方称单卡 3090 约 2 小时量级可复现。

## RAG / 知识库

- [langgenius/dify](https://github.com/langgenius/dify) — 可搭建智能体工作流和 RAG 应用的开源平台，模型与工具接入较丰富。
- [infiniflow/ragflow](https://github.com/infiniflow/ragflow) — 面向文档解析与检索增强生成的引擎。
- [labring/FastGPT](https://github.com/labring/FastGPT) — 国内常用的知识库与可视化 AI 工作流平台。
- [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm) — 一站式本地知识库与对话应用，可对接多种模型。
- [run-llama/llama_index](https://github.com/run-llama/llama_index) — 把文档接入 LLM 的数据框架，常用于 RAG 开发。
- [microsoft/graphrag](https://github.com/microsoft/graphrag) — 微软开源的图结构检索增强生成方案。
- [HKUDS/LightRAG](https://github.com/HKUDS/LightRAG) — 较轻量的检索增强生成实现（EMNLP 相关工作）。
- [milvus-io/milvus](https://github.com/milvus-io/milvus) — 面向大规模向量检索的开源数据库。
- [qdrant/qdrant](https://github.com/qdrant/qdrant) — 高性能向量数据库与检索引擎。
- [chroma-core/chroma](https://github.com/chroma-core/chroma) — 面向 AI 应用的检索与向量存储基础设施。
- [mem0ai/mem0](https://github.com/mem0ai/mem0) — 给智能体用的记忆层，用于跨会话保存上下文。

## 图像 / 视频 / 文档识别

- [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI) — 节点式本地扩散模型工作台，图像与视频工作流都很常见；当前官方仓库在 `Comfy-Org` 下。
- [huggingface/diffusers](https://github.com/huggingface/diffusers) — Hugging Face 的扩散模型库，支持图像、视频和音频生成。
- [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) — 把 PDF 和图片转成结构化文字的 OCR 工具箱。最近一次推送在 2026-09（核查时仍未 archive）。
- [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) — 开源 AI 视频剪辑桌面工具，可贴链接在本地生成短视频、字幕、封面和发布文案。
- [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) — 给编程助手用的本地 FFmpeg 剪辑技能，42 个工具，不走云、不用 Key；MIT。
- [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) — HeyGen 开源的 AI 视频编辑器，可用 Studio 或编程代理技能，把 HTML/CSS/JS 和素材渲成确定性 MP4；Apache-2.0。

本分类已核验并收录 heygen-com/hyperframes；其他尚未单独核验的视频生成仓库仍不列入。

## 语音

- [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) — OpenAI Whisper 的 C/C++ 移植，适合本地语音转写。
- [RVC-Boss/GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) — 少样本语音克隆与语音合成工具，中文社区使用较多。
- [fishaudio/fish-speech](https://github.com/fishaudio/fish-speech) — 开源语音合成项目（Fish Speech）。
- [SWivid/F5-TTS](https://github.com/SWivid/F5-TTS) — 基于 Flow Matching 的开源 TTS（F5-TTS 论文官方代码）。

## 效率工具

- [n8n-io/n8n](https://github.com/n8n-io/n8n) — 可自托管的工作流自动化平台，已内置不少 AI 相关能力。
- [open-webui/open-webui](https://github.com/open-webui/open-webui) — 面向 Ollama 和 OpenAI 兼容接口的友好 Web 界面。
- [lobehub/lobehub](https://github.com/lobehub/lobehub) — LobeHub 桌面/协作向 AI 工作区。查询 `lobehub/lobe-chat` 时接口返回此仓库，说明项目已迁到新名。
- [CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio) — 聚合多种模型与智能体的桌面 AI 工作区（Cherry Studio）。
- [microsoft/markitdown](https://github.com/microsoft/markitdown) — 把 Office 文档、PDF 等转换成 Markdown 的 Python 工具。
- [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) — 把网页转成可供 LLM 使用的结构化数据。
- [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) — 面向 AI 的网页抓取与内容提取工具。
- [dream-num/univer](https://github.com/dream-num/univer) — Apache-2.0 的开源 Office SDK：把表格/文档嵌进自己的产品，Facade API 可供应用或 Agent 读写单元格并读取公式重算结果。
- [meta/astryx](https://github.com/meta/astryx) — Meta 开源的设计系统，人和智能体可按同一套 CLI 与文档使用；MIT，目前 Beta。
- [n8n-io/nod](https://github.com/n8n-io/nod) — n8n 开源的个人电脑代理，可在真实网站上操作，行动前先征求确认；Apache-2.0，研究预览。
- [mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork) — 开源团队工作台，一个智能体执行、另一个验收，最终由人确认；MIT，公开测试。
- [heydamir/unslop](https://github.com/heydamir/unslop) — 给 Claude Code、Codex 和 Antigravity 用的技能，把带有明显 AI 痕迹的界面改成更有设计方向的样子；CC BY 4.0。
- [FrigadeHQ/yogurt](https://github.com/FrigadeHQ/yogurt) — 在本机录麦克风和通话声音、本地转写和写纪要的开源会议笔记工具，不必让机器人进会；MIT。
- [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) — Obsidian 官方维护的 Agent Skills，让编程助手编写和编辑双链笔记、Bases 和画布；MIT。

---

## 核查摘记

| 仓库 | 核查当日约略 Star | 最近推送（GitHub UTC） | 未归档 |
| --- | ---: | --- | --- |
| openai/codex | 135123 | 2026-11-13 | 是 |
| cline/cline | 71576 | 2026-11-13 | 是 |
| continuedev/continue | 36466 | 2026-11-05 | 是 |
| OpenHands/OpenHands | 93376 | 2026-11-13 | 是 |
| aaif-goose/goose | 56517 | 2026-11-13 | 是 |
| browser-use/browser-use | 120878 | 2026-11-13 | 是 |
| langchain-ai/langchain | 149436 | 2026-11-13 | 是 |
| langchain-ai/langgraph | 44887 | 2026-11-13 | 是 |
| crewAIInc/crewAI | 60835 | 2026-11-13 | 是 |
| microsoft/autogen | 61800 | 2026-11-12 | 是 |
| openai/openai-agents-python | 30648 | 2026-11-13 | 是 |
| pydantic/pydantic-ai | 21183 | 2026-11-13 | 是 |
| huggingface/smolagents | 30349 | 2026-11-10 | 是 |
| ollama/ollama | 186844 | 2026-11-13 | 是 |
| ggml-org/llama.cpp | 134752 | 2026-11-13 | 是 |
| vllm-project/vllm | 96859 | 2026-11-13 | 是 |
| sgl-project/sglang | 38809 | 2026-11-13 | 是 |
| huggingface/transformers | 168937 | 2026-11-13 | 是 |
| unslothai/unsloth | 79414 | 2026-11-13 | 是 |
| langgenius/dify | 161075 | 2026-11-13 | 是 |
| infiniflow/ragflow | 94106 | 2026-11-13 | 是 |
| labring/FastGPT | 30037 | 2026-11-13 | 是 |
| Mintplex-Labs/anything-llm | 68239 | 2026-11-13 | 是 |
| run-llama/llama_index | 52885 | 2026-11-11 | 是 |
| microsoft/graphrag | 36640 | 2026-11-09 | 是 |
| HKUDS/LightRAG | 40683 | 2026-11-13 | 是 |
| milvus-io/milvus | 46654 | 2026-11-13 | 是 |
| qdrant/qdrant | 35531 | 2026-11-13 | 是 |
| chroma-core/chroma | 29679 | 2026-11-07 | 是 |
| mem0ai/mem0 | 68901 | 2026-11-06 | 是 |
| Comfy-Org/ComfyUI | 146577 | 2026-11-13 | 是 |
| huggingface/diffusers | 34916 | 2026-11-13 | 是 |
| PaddlePaddle/PaddleOCR | 92650 | 2026-09-16 | 是 |
| ggml-org/whisper.cpp | 55149 | 2026-11-13 | 是 |
| RVC-Boss/GPT-SoVITS | 64922 | 2026-11-11 | 是 |
| fishaudio/fish-speech | 33705 | 2026-11-13 | 是 |
| SWivid/F5-TTS | 15575 | 2026-11-03 | 是 |
| n8n-io/n8n | 210354 | 2026-11-13 | 是 |
| open-webui/open-webui | 158532 | 2026-11-12 | 是 |
| lobehub/lobehub | 85231 | 2026-11-13 | 是 |
| CherryHQ/cherry-studio | 53477 | 2026-11-13 | 是 |
| microsoft/markitdown | 195158 | 2026-11-07 | 是 |
| firecrawl/firecrawl | 201370 | 2026-11-13 | 是 |
| unclecode/crawl4ai | 87299 | 2026-11-12 | 是 |
| alibaba/open-code-review | 51444 | 2026-11-14 | 是 |
| backnotprop/plannotator | 11134 | 2026-11-15 | 是 |

共 46 个仓库。今日（2026-11-15）增补 open-code-review、plannotator；其余行的星数仍以 2026-11-13 核查为准。

今日（2026-11-19）再增补 `google-research/paper-orchestra`（Agent 框架）、`google-labs-code/stitch-skills`（编程助手）。星数以北京时间 2026-11-19 07:05 GitHub API 为准：PaperOrchestra 4,226（当日 Trending +1,529），Stitch Skills 10,381（当日 Trending +369）。其余行的星数仍以 2026-11-13 核查为准。

今日（2026-11-20）在上述 2 项仍未提交的前提下，一并写入清单，并再增补 `cursor/plugins`、`cathrynlavery/diagram-design`（编程助手）和 `jingyaogong/minimind`（本地大模型）。今日 3 项星数以北京时间 2026-11-20 07:03 GitHub API 为准；昨日 2 项星数仍用 11-19 07:05 的数字，未用次日接口回写。历史表中其余行的星数仍以 2026-11-13 核查为准。

| 仓库 | 约略 Star | 当日 Trending | 最近推送（GitHub UTC） | 许可证 | 星数核查时间（北京） |
| --- | ---: | ---: | --- | --- | --- |
| google-labs-code/stitch-skills | 10381 | +369 | 2026-11-18 | — | 2026-11-19 07:05 |
| google-research/paper-orchestra | 4226 | +1529 | 2026-11-15 | — | 2026-11-19 07:05 |
| cursor/plugins | 17537 | +383 | 2026-11-19T22:12:08Z | API 字段为 null；README 写 MIT | 2026-11-20 07:03 |
| jingyaogong/minimind | 66827 | +301 | 2026-11-18T15:09:40Z | Apache-2.0 | 2026-11-20 07:03 |
| cathrynlavery/diagram-design | 68599 | +402 | 2026-11-19T00:17:05Z | MIT | 2026-11-20 07:03 |

`cathrynlavery/diagram-design` 总星数较高（约 6.86 万，2026-04-16 创建），仍予收录，是因为官方 README 的安装和出图路径清楚，且许可证为 MIT。清单正文不写入星数。

今日（2026-11-21）增补 Tracer-Cloud/opensre（编程助手）和 zhouxiaoka/autoclip（图像 / 视频）。星数以北京时间 2026-11-21 07:08 GitHub API 为准：OpenSRE 13,580（当日 Trending +465，标题向下取整为 460），AutoClip 12,144（当日 Trending 约 +983，标题向下取整为 980）。历史表中其余行的星数仍以原先核查日为准。

未列入的例子（避免把不活跃或未核实项目写进清单）：

- `Aider-AI/aider` 存在且未归档，但最近推送为 2026-05-22，偏旧，本次暂不放入「活跃维护」主清单。
- `FlowiseAI/Flowise` 在检索结果中显示 **archived**，不收录。
- 部分 2026 年新出现的超高 Star「agent harness」仓库存在刷星风险，即使数字很高也未收入。

今日（2026-11-23）增补 pingdotgg/t3code、vercel-labs/agent-browser（编程助手）。星数以北京时间 2026-11-23 约 07:05 GitHub API 为准：T3 Code 71,502，agent-browser 53,410。二者当天不在 GitHub Daily Trending 前排。并补入 erkamyaman/rust-anything（编程助手，7,382 星，北京时间 2026-11-22 约 07:20 API）与 kajisho5/ffmpeg-skill（图像 / 视频 / 文档识别，9,254 星，同次核查）。历史表中其余行的星数仍以原先核查日为准。

---

今日（2026-11-24）增补 thedotmack/claude-mem（编程助手）和 meta/astryx（效率工具）。星数以北京时间 2026-11-24 约 07:08 GitHub API 为准：Claude-Mem 119,317，Astryx 32,555。二者当天不在 GitHub Daily Trending 前排。历史表中其余行的星数仍以原先核查日为准。

今日（2026-11-26）增补 n8n-io/nod 与 mdiri-ai/SoduWork（效率工具）。星数以北京时间 2026-11-26 约 07:05 GitHub API 为准：Nod 3,556，SoduWork 8,116。二者均为研究预览/公开测试，星数按原数记录。历史表中其余行的星数仍以原先核查日为准。

今日（2026-11-27）增补 stablyai/orca（编程助手）与 heydamir/unslop（效率工具），并补入昨日已写好但未提交的 n8n-io/nod 与 mdiri-ai/SoduWork。星数以北京时间 2026-11-27 约 07:20 GitHub API 为准：Orca 140,315，Unslop 22,197；Nod 与 SoduWork 仍用 11-26 07:05 的数字。历史表中其余行的星数仍以原先核查日为准。

今日（2026-11-29）增补 FrigadeHQ/yogurt（效率工具）与 DIYgod/pinky（编程助手），并补入 11-28 已写好但因 9 点批次未跑而未提交的 heygen-com/hyperframes（图像 / 视频）与 langchain-ai/deepagents（Agent 框架）。星数以北京时间 2026-11-29 约 09:05 GitHub API 为准：Yogurt 3,835，Pinky 2,869，HyperFrames 92,108，Deep Agents 31,659。清单正文不写入星数。历史表中其余行的星数仍以原先核查日为准。

今日（2026-12-01）增补 obsidianmd/obsidian-skills（效率工具）与 ag-ui-protocol/ag-ui（Agent 框架），并补入 11-30 已写好但因 9 点批次未跑而未提交的 HKUDS/CLI-Anything 与 milind-soni/OpenMausBot（编程助手）。星数以北京时间 2026-12-01 约 09:05 GitHub API 为准：Obsidian Skills 55,349，AG-UI 22,280；OpenMausBot 29,374（同日稍后再次查询）。CLI-Anything 因接口限额未能在 9 点刷新，仍用 11-30 上午的 68,143。清单正文不写入星数。历史表中其余行的星数仍以原先核查日为准。品牌词保持「财宝ai资讯」。

更多每日 AI 资讯见「财宝ai资讯（AI直冲）」：https://www.aizc.club/blog
