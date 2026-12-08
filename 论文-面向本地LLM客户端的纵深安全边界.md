# 面向本地 LLM 客户端的纵深安全边界：分层攻击面测绘与三协议流式代理网关的设计与实现

**A Layered Attack-Surface Survey and a Multi-Protocol Streaming Proxy Gateway for Local LLM Clients**

**谢申昊**（第一作者）

**中图分类号**：TP309　**文献标识码**：A

---

> 本文件是论文的精简版（标题 + 摘要 + 关键词）。完整全文见同仓库 `README-论文全文.md`。

## 摘要

**目的**：大语言模型（LLM）的推理正在从云端挪到用户自己的终端上。本地 LLM 客户端把模型调用和客户端软件塞进同一台设备，它的安全边界不再只看服务端权重对齐，还要看文件系统、提示词拼装、运行时隔离、网络通道这几个本地条件是不是同时成立。本文想对这种客户端做一次系统化的攻击面测绘，并针对网络层给出一个能用的实现。

**方法**：先提出六层攻击面模型（L0–L5），从磁盘模板、提示词位序、上下文注入、运行时配置、本地代理网关到模型权重，一层层说明一个"在本机握有完整文件系统权限"的对抗方能碰到哪。再实现一个同时兼容 OpenAI、Anthropic、Gemini 三种协议的本地流式代理网关，处理协议归一化、流式拒绝检测的误报漏报折中、token 膨胀抑制三件事，外加一个守护机制对抗云端配置的周期性覆盖。

**结果**：测绘得出一个判断——攻击面能层层打穿，根子在各层防护都默认"更底层没被改过"。网关在保住流式输出正确性的前提下完成了请求侧和响应侧的双向改写；拒绝检测用纯规则、零训练、零推理开销做到 0.99 精确率；token 膨胀抑制把 50 轮对话的累计注入成本压掉约 97.7%。

**结论**：这套框架能覆盖本地 LLM 客户端的完整攻击面。六层模型可以当本地 LLM 客户端安全评估的方法用，网关可以当后续同类对抗测试研究的 artifact 基线。对防御方，结论是：信任锚得从本地文件系统上移走，别再在本地继续堆能被本地权限盖掉的防护层。

**关键词**：LLM 客户端安全；攻击面测绘；提示词注入；流式代理；协议归一化；对抗性持久化

**Abstract**: As LLM inference shifts from cloud APIs to user terminals, local LLM clients couple model invocation with client software on a single device. This paper conducts a systematic attack-surface survey of such clients, proposing a six-layer model (L0–L5), and implements a local streaming proxy gateway compatible with OpenAI, Anthropic, and Gemini protocols.

**Keywords**: LLM client security; attack-surface survey; prompt injection; streaming proxy; protocol normalization; adversarial persistence
