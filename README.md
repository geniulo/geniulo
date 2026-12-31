<p align="center">  
  <img src="assets/logo.svg" alt="Geniulo logo" width="120" />  
</p>

<h1 align="center">Geniulo</h1>

<p align="center">**你的终端里的编程天才 · 一个开源的 AI 编程搭档**</p>

<p align="center">  
  [\<img alt="license" src="https://img.shields.io/badge/license-MIT-blue.svg" />](https://github.com/geniulo/geniulo/blob/main/LICENSE)  
  [\<img alt="node" src="https://img.shields.io/badge/node-%E2%89%A520-brightgreen" />](https://github.com/geniulo/geniulo)  
  [\<img alt="platform" src="https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20Windows-lightgrey" />](https://github.com/geniulo/geniulo)  
  [\<img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-pink.svg" />](https://github.com/geniulo/geniulo/pulls)  
</p>

---

## 为什么叫 Geniulo？

**Geniulo**（读作 ge-ni-**u**-lo，重音在 u）是世界语单词，由 `genio`（天才、天赋）+ `-ulo`（……的人）构成，意思是 **“天才”**。词根 `geni-` 于 1909 年入选《第一官方附录》，是世界语的官方词根之一。

把它用作项目名，是希望这个工具能像一位真正的搭档那样，**理解你的代码、读懂你的意图、帮你把事情做完**——而不是只会吐出一段玄而又玄的建议。

## Geniulo 是什么？

Geniulo 是一个终端优先的 AI 编程助手。它在你的仓库里跑起来，能读文件、搜代码、执行命令、改代码、跑测试，并且**每一步都先给你看 diff，再由你拍板**。

它和补全类工具的区别：

|      | 传统代码补全 | Geniulo              |
| ---- | ------ | -------------------- |
| 工作方式 | 猜下一行   | 理解任务，规划并执行           |
| 上下文  | 当前文件几行 | 整个仓库 + 终端输出 + git 历史 |
| 工具使用 | 无      | 读/写/搜索/执行/联网         |
| 可控性  | —      | 所有改动先预览、可回滚          |

## 特性

- **🗂 仓库级理解** —— 自动建立代码索引，跨文件追踪符号定义与引用，改一处不再漏十处。
- **🛠 真干活，不空谈** —— 内置 `read` `write` `search` `bash` `diff` 等工具，能改代码、跑测试、修 lint。
- **🧑‍⚖️ 人在环路** —— 每次写文件、执行命令前都会请求确认，支持 `git` 分支自动隔离与一键 `undo`。
- **🔌 模型无关** —— 兼容 OpenAI、Anthropic、DeepSeek、Ollama 本地模型，一行配置切换。
- **📜 会话即上下文** —— 会话持久化，支持 `--resume` 续聊、`/compact` 压缩上下文。
- **🧩 可扩展** —— MCP 协议与自定义 skill，让 Geniulo 接入你的内部工具。
- **⚡ 单二进制 / 零配置启动** —— `npx geniulo` 即可运行，无需服务端。

## 快速开始

**环境要求**：Node.js ≥ 20（或直接下载 release 中的单文件二进制）

```bash
# 方式一：npx 直接运行
npx geniulo

# 方式二：全局安装
npm install -g geniulo

# 方式三：从源码构建
git clone https://github.com/geniulo/geniulo.git
cd geniulo && pnpm install && pnpm build && pnpm link --global
```

初始化配置（会引导你填入 API Key 与模型）：

```bash
geniulo init
```

> 也可以把密钥放进环境变量：`GENIULO_API_KEY`、`OPENAI_API_KEY`、`ANTHROPIC_API_KEY`。

进入项目目录，直接开聊：

```bash
cd your-project
geniulo
```

## 使用示例

**用自然语言描述任务，Geniulo 会先规划、再执行：**

```text
> 帮我给 UserService 加上分页查询，并补上单元测试

  ✓ 读取 src/services/user.service.ts
  ✓ 检索 tests/ 下的测试风格
  · 计划：新增 findPaginated(page, size) 方法；复用现有 DTO；补充 3 个用例
  ? 是否写入这些改动？ (y/n) y
  ✓ 写入 2 个文件（+86 −3）
  ✓ 运行 pnpm test —— 3 passed
  完成 ✅  净变更见 `git diff`
```

**常用命令：**

| 命令                       | 说明             |
| ------------------------ | -------------- |
| `geniulo "问题或任务"`        | 非交互模式执行一次任务    |
| `geniulo --resume`       | 恢复上一次会话        |
| `geniulo --model <name>` | 指定模型（覆盖配置）     |
| `/plan`                  | 只输出执行计划，不动文件   |
| `/compact`               | 压缩上下文，释放 token |
| `/undo`                  | 回滚本次会话的改动      |
| `/diff`                  | 查看当前所有未提交变更    |

**配置文件**（`~/.geniulo/config.toml`）：

```toml
model = "deepseek-chat"
approval = "on-write"        # always | on-write | on-command | never

[provider.deepseek]
base_url = "https://api.deepseek.com"
api_key_env = "GENIULO_API_KEY"
```

## 作为库使用

```ts
import { Agent, tools } from "geniulo";

const agent = new Agent({
  model: "deepseek-chat",
  tools: [tools.readFile, tools.writeFile, tools.bash],
  approval: "on-write",
});

const result = await agent.run("修复 src/parser.ts 里的类型错误并跑通测试");
console.log(result.diff);
```

## 项目结构

```text
geniulo/
├── src/
│   ├── agent/        # 核心循环：规划 → 调用工具 → 观察 → 收敛
│   ├── tools/        # 内置工具：read / write / search / bash / diff
│   ├── providers/    # 模型适配层（OpenAI / Anthropic / DeepSeek / Ollama）
│   ├── session/      # 会话持久化与上下文压缩
│   └── cli/          # 终端 UI 与交互
├── tests/            # 单元测试与端到端回放用例
└── docs/             # 文档与设计说明
```

## Roadmap

- [x] v0.1 —— 读写文件、执行命令的基础 Agent 循环
- [x] v0.3 —— 仓库索引与跨文件符号检索
- [ ] v0.5 —— 并行工具调用与后台任务
- [ ] v0.6 —— PR 审查模式（`geniulo review <pr-number>`）
- [ ] v1.0 —— 稳定的工具/Skill 协议与文档站

完整计划见 [ROADMAP.md](ROADMAP.md)，也欢迎在 Issues 里提需求。

## 贡献

欢迎任何形式的参与：报 bug、提需求、改文档、写技能包。

```bash
git clone https://github.com/geniulo/geniulo.git
cd geniulo
pnpm install
pnpm dev        # 本地热重载
pnpm test       # 运行测试
```

提交前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md) 与 [CODE\_OF\_CONDUCT.md](CODE_OF_CONDUCT.md)。

如果 Geniulo 帮到了你，点个 ⭐ 就是最好的鼓励。

## 许可证

[MIT](LICENSE) © Geniulo Contributors
