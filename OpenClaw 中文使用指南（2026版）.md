
---

# 一、OpenClaw 是什么？

**OpenClaw** 是一个本地运行的 AI Agent 框架，核心能力包括：

- 🤖 本地/远程大模型调用
    
- 💬 多渠道接入（Telegram / Discord / WhatsApp 等）
    
- 🧠 记忆系统（Memory）
    
- 🔌 插件与技能（Plugins / Skills）
    
- 🧩 Agent 自动执行任务（Agent Loop）
    

👉 简单理解：  
**OpenClaw = 本地 Agent 操作系统 + 消息中枢 + AI 调度器**

---

# 二、基础概念（必须理解）

|概念|说明|
|---|---|
|Gateway|核心服务（WebSocket），所有能力中枢|
|Agent|AI 执行单元|
|Channel|外部通信渠道（Telegram 等）|
|Node|执行环境（运行任务）|
|Memory|长期记忆系统|
|Skills|可调用能力（工具）|

---

# 三、安装后第一步（初始化）

### 1️⃣ 初始化配置

```bash
openclaw setup
```

👉 作用：

- 创建配置文件
    
- 初始化 Agent 工作空间
    
- 设置基础路径
    

---

### 2️⃣ 运行引导配置（推荐）

```bash
openclaw configure
```

👉 会引导你配置：

- 模型 API（OpenAI / Anthropic / 本地模型）
    
- 渠道（Telegram 等）
    
- Gateway
    
- Agent 默认行为
    

---

### 3️⃣ 启动核心服务（必须）

```bash
openclaw gateway
```

默认：

```
ws://127.0.0.1:18789
```

👉 如果端口冲突：

```bash
openclaw gateway --force
```

---

# 四、快速上手（最短路径）

## ✅ 1. 运行一个 Agent

```bash
openclaw agent --message "总结今天日志"
```

---

## ✅ 2. 发送消息（例如 Telegram）

```bash
openclaw message send \
  --channel telegram \
  --target @yourchat \
  --message "Hello"
```

---

## ✅ 3. 查看系统状态

```bash
openclaw status
```

---

## ✅ 4. 打开控制台 UI

```bash
openclaw dashboard
```

---

# 五、核心功能详解

---

## 1️⃣ 模型管理（models）

```bash
openclaw models
```

### 常用操作：

```bash
openclaw models scan      # 扫描可用模型
openclaw models list      # 查看模型
openclaw models set       # 设置默认模型
```

👉 支持：

- OpenAI
    
- Anthropic
    
- 本地模型（Ollama / vLLM）
    

---

## 2️⃣ 渠道接入（channels）

```bash
openclaw channels
```

### Telegram 接入示例：

```bash
openclaw channels login telegram
```

👉 功能：

- 接收消息 → Agent处理 → 自动回复
    

---

## 3️⃣ Agent 管理（agents）

```bash
openclaw agents
```

👉 能力：

- 多 Agent 隔离运行
    
- 不同任务不同 Agent
    
- 权限/记忆隔离
    

---

## 4️⃣ Memory（记忆系统）

```bash
openclaw memory search "关键词"
```

👉 用途：

- 长期上下文
    
- 用户习惯
    
- 知识库
    

---

## 5️⃣ Skills（技能系统）

```bash
openclaw skills list
```

👉 类似：

- 插件 / Tool / Function calling
    

---

## 6️⃣ 插件系统（plugins）

```bash
openclaw plugins
```

👉 扩展能力：

- 数据抓取
    
- API调用
    
- 自动化任务
    

---

## 7️⃣ 定时任务（cron）

```bash
openclaw cron
```

👉 示例：

```bash
每天早上生成报告
自动监控市场
```

---

## 8️⃣ 日志系统（logs）

```bash
openclaw logs
```

👉 用于：

- 调试 Agent 行为
    
- 查看错误
    

---

## 9️⃣ 健康检查（doctor）

```bash
openclaw doctor
```

👉 自动检测：

- Gateway
    
- Channel
    
- 配置问题
    

---

# 六、高级玩法（重点）

---

## 🧠 1. 打造“类 Samantha”助手

结合：

- OpenClaw（调度）
    
- LLM（大脑）
    
- 语音（TTS/STT）
    
- Memory（记忆）
    

👉 实现：

- 主动对话
    
- 长期记忆
    
- 个性化助手
    

---

## 🔄 2. 自动化 Agent 工作流

示例：

```bash
用户发消息 → Agent → 调用 Skill → 返回结果
```

应用：

- 投资分析（你正在做的）
    
- 自动总结会议
    
- 数据监控
    

---

## 🧩 3. 多 Agent 协作

```bash
研究Agent + 写作Agent + 审核Agent
```

---

## 🧱 4. 本地 + 云混合架构

|部分|位置|
|---|---|
|OpenClaw|NAS / VPS|
|模型|云端 API|
|Memory|本地|

---

# 七、开发者模式（重要）

## Dev 环境

```bash
openclaw --dev gateway
```

特点：

- 独立配置目录
    
- 不影响主环境
    
- 默认端口：19001
    

---

## Profile（多环境）

```bash
openclaw --profile test gateway
```

👉 用于：

- 多项目隔离
    
- 多用户
    

---

# 八、常见问题

---

## ❓ Gateway 启动失败

```bash
openclaw gateway --force
```

---

## ❓ Agent 没反应

检查：

```bash
openclaw status
openclaw logs
```

---

## ❓ Telegram 收不到消息

检查：

```bash
openclaw channels
openclaw doctor
```

---

## ❓ 模型不可用

检查：

```bash
openclaw models list
```

---

# 九、推荐使用架构（你的场景）

你之前提到：

👉 NAS + OpenClaw + 投资分析 + Samantha

推荐架构👇

```
OpenClaw（NAS）
   ↓
Gateway
   ↓
Agent
   ↓
LLM（云）
   ↓
Memory（本地）
   ↓
Telegram / App
```

---

# 十、总结（最重要的3点）

1️⃣ **先跑 Gateway，再谈一切**  
2️⃣ **Agent 是核心执行单元**  
3️⃣ **Channel = 输入输出接口**

---

# 如果你想继续深入

我可以帮你做👇

- 🧠 OpenClaw + 投资分析系统（Miracle）完整架构
    
- 🗣️ 实现《Her》Samantha 语音助手方案
    
- 🧩 最优插件/技能组合
    
- ⚙️ NAS 性能优化方案（你用的是 DS720+）
    

直接说你下一步想做哪一块 👍