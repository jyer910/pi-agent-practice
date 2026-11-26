# 实践课2：小组组织建仓与Pi‑Agent源码阅读

## 一、源码获取

### 1. 小组Fork仓库说明
组长将课程仓库Fork到小组Organization组织下，不放置在组长个人账号下。

小组仓库地址：[https://github.com/open-source-slackers/pi-hunnu-2026](https://github.com/open-source-slackers/pi-hunnu-2026)

实际clone地址：[https://github.com/open-source-slackers/pi-hunnu-2026.git](https://github.com/open-source-slackers/pi-hunnu-2026.git)
> 截图1：Fork到小组组织的GitHub仓库主页截图

![小组组织仓库主页](images/组织仓库.png)

### 2. 本地源码版本信息

执行命令：

```bash

git remote -v

git branch --show-current

git rev-parse HEAD

git status --short

pwd

ls -l
```

> 截图2：本人clone后的仓库信息截图

![本人clone后的仓库信息](images/S1.png)

> 截图3：本人clone后源码目录截图

![源码目录截图](images/源码目录截图.png)


## 二、模块分析

### 1. 模块信息分析表

> 说明：仅统计运行时直接内部依赖，开发依赖 devDependencies 不计入；依赖列使用 package.json 中的实际包名，包名与源码目录对应关系为：schema → @earendil-works/pi-schema，telemetry → @earendil-works/pi-telemetry，ai → @earendil-works/pi-ai，codemode → @earendil-works/pi-codemode，durable → @earendil-works/pi-durable，agent → @earendil-works/pi-agent-core，其余模块同理。

| 子文件夹 | 代码主要实现什么功能 | 本模块 build 执行什么、生成什么 | 直接依赖哪些内部模块 | 依据文件或代码位置 |
|---|---|---|---|---|
| `telemetry` | 实现和后端无关的遥测契约、类型 schema 工具，提供遥测上下文、空实现、内存适配器，支持指标统计、跨进程上下文传播与 span 链接，不含导出器。 | 执行`tsc -p tsconfig.build.json`编译 TS 源码，输出 dist 目录，生成 js 代码与 d.ts 类型声明，提供`.`、`./render`、`./testing`三个导出入口。 | 无内部模块依赖（dependencies 无`@pi‑hunnu/*`内部包，仅 devDependencies 开发依赖） | telemetry/package.json、telemetry/README.md |
| `schema` | 实现无 eval 的 JSON Schema 构建与校验，支持 2020‑12、draft7 规范，提供校验、类型推导、数据强制转换能力 | 执行`tsc -p tsconfig.build.json`编译 TS 源码，输出 dist 目录，生成 js 代码与 d.ts 类型声明，提供`.`、`./formats`两个导出入口 | 无 | schema/package.json、schema/README.md |
| `chord` | 跨进程对象运行时，提供契约、存储、链路、插件热重载、HTTP、worker、网页与终端客户端能力 | 执行`tsc -p tsconfig.build.json`编译 TS 源码，输出 dist 目录，生成 js 代码与 d.ts 类型声明，提供`.`、`./context`、`./delta`等多个导出入口 | @earendil‑works/pi‑schema、@earendil‑works/pi‑telemetry | chord/package.json、chord/README.md |
| `tui` | 差分渲染终端 UI 框架，提供组件、布局、输入处理、markdown 渲染、内联图片，实现无闪烁交互式 CLI 应用 | 执行`tsc -p tsconfig.build.json`编译 TS 源码，输出 dist 目录，生成 js 代码与 d.ts 类型声明，提供`.`导出入口 | 无 | tui/package.json、tui/README.md |
| `codemode` | 基于 QuickJS‑WASM 提供沙盒 JS 执行环境，脚本仅可调用注入工具，支持多运行时沙盒实现 | 执行`tsc -p tsconfig.build.json`编译 TS 源码，输出 dist 目录，生成 js 代码与 d.ts 类型声明，提供`.`、`./declarations`、`./source`、`./portable`、`./cloudflare`、`./worker`导出入口 | 无 | codemode/package.json、codemode/README.md |
| `mcp` | MCP 协议的客户端实现，支持多种通信方式，处理协议交互逻辑，具备 OAuth 鉴权能力，还提供用于单元测试的模拟传输工具 | 执行`tsc -p tsconfig.build.json`编译 TS 源码，输出 dist 目录，生成 js 代码与 d.ts 类型声明，提供`.`、`./oauth`、`./testing`导出入口 | 无 | mcp/package.json、mcp/README.md |
| `ai` | 统一 LLM 接口，支持多模型厂商、鉴权、工具调用、流式输出、图像生成、分类、遥测与跨提供商会话切换 | 执行`npm run generate-models`再`tsc -p tsconfig.build.json`，输出 dist 目录，生成 js 代码与 d.ts 类型声明，提供`.`、`./models`、`./compat`等多个导出入口 | @earendil‑works/pi‑schema、@earendil‑works/pi‑telemetry | ai/package.json、ai/README.md |
| `durable` | 实现 AI 对话持久化运行能力，程序崩溃退出后重启可恢复上次对话进度；支持扩展自定义工具插件；兼容内存、SQLite 等多种存储方案；负责各类任务的排队调度与执行 | 执行`tsc -p tsconfig.build.json`编译 TS 源码，输出 dist 目录，生成 js 代码与 d.ts 类型声明，提供`.`、`./env`、`./codemode`等多个导出入口 | @earendil‑works/chord、@earendil‑works/pi‑ai、@earendil‑works/pi‑codemode、@earendil‑works/pi‑schema、@earendil‑works/pi‑telemetry | durable/package.json、durable/README.md |
| `env` | 为 Pi‑Durable 提供远程执行环境，通过 SSH 部署守护进程，支持远程文件操作与进程调用 | 执行`tsc -p tsconfig.build.json`编译 TS 源码，输出 dist 目录，生成 js 代码与 d.ts 类型声明，提供`.`导出入口 | @earendil‑works/chord、@earendil‑works/pi‑durable | env/package.json、env/README.md |
| `agent` | 实现带状态的 AI 智能体，管理对话会话流转、工具调用执行、事件流式推送以及会话状态，依赖 pi‑ai 完成大模型底层交互。 | 执行`tsc -p tsconfig.build.json`编译 TS 源码，输出 dist 目录，生成 js 代码与 d.ts 类型声明，提供`.`导出入口 | @earendil‑works/pi‑ai、@earendil‑works/pi‑schema | agent/package.json、agent/README.md |
| `coding-agent` | 面向编码场景的命令行 AI 智能体，内置文件读写、编辑、Shell 执行等工具；具备会话保存管理、交互式终端界面，同时对外提供 RPC 调用入口 | 先通过`tsc -p tsconfig.build.json`编译 TypeScript 源码，再运行打包脚本；输出 dist 目录，生成 JS 代码、d.ts 类型声明以及 CLI 可执行程序，提供`.`、`./rpc‑entry`导出入口 | @earendil‑works/pi‑agent‑core、@earendil‑works/pi‑ai、@earendil‑works/pi‑codemode、@earendil‑works/pi‑mcp、@earendil‑works/pi‑tui | coding‑agent/package.json、coding‑agent/README.md |

### 2. 模块构建拓扑顺序（底层优先编译）

| 构建批次 | 模块 | 对应层级 |
|---|---|---|
| 第1批 | `telemetry`、`schema`、`tui`、`codemode`、`mcp` | Level0 基础设施层 |
| 第2批 | `chord`、`ai` | Level1 核心引擎层 |
| 第3批 | `agent`、`durable` | Level2 业务能力层 |
| 第4批 | `env`、`coding-agent` | Level3 上层应用入口 |

### 3. 模块层级划分依据

本项目采用四层单向分层架构，按照单一职责原则进行模块拆分：

1. Level0 基础设施层：提供通用底层基础能力，模块之间尽量不互相依赖，作为整个项目的底座；

2. Level1 核心引擎层：封装运行时、大模型调用等通用引擎能力，依赖基础设施层；

3. Level2 业务能力层：实现智能体循环、会话持久化等业务逻辑，依赖引擎层与基础设施层；

4. Level3 上层应用入口：面向终端用户交付可执行程序，组装下层全部能力。

绘图规则：箭头方向为使用方 → 被依赖方；本图仅绘制运行时直接依赖，开发依赖不展示；整体单向依赖，不存在反向依赖，降低模块耦合。

### 4. 模块依赖关系图

> 可阅读渲染图：

![模块依赖图](images/architecture.png)

> 可编辑图源文件：

[`architecture.mmd`](./architecture.mmd)

GitHub 暂不支持 .mmd 直接预览，完整源码已内嵌于下方代码块

```mermaid
graph TD
    %% 样式定义
    classDef layer3 fill:#f9d0c4,stroke:#e6a28a,stroke-width:2px,color:#333;
    classDef layer2 fill:#fff2cc,stroke:#d6b656,stroke-width:2px,color:#333;
    classDef layer1 fill:#dae8fc,stroke:#6c8ebf,stroke-width:2px,color:#333;
    classDef layer0 fill:#d5e8d4,stroke:#82b366,stroke-width:2px,color:#333;

    %% Level 3: 终端应用与入口层
    subgraph L3 ["上层应用包 (Level 3: 交付与入口)"]
        coding-agent["coding-agent<br>编码 CLI 智能体"]:::layer3
        env["env<br>远程 SSH 执行环境"]:::layer3
    end

    %% Level 2: 业务逻辑层
    subgraph L2 ["中间能力包 (Level 2: 业务与状态编排)"]
        agent["agent<br>带状态 AI 智能体"]:::layer2
        durable["durable<br>持久化会话运行时"]:::layer2
    end

    %% Level 1: 核心服务层
    subgraph L1 ["中间能力包 (Level 1: 核心引擎)"]
        ai["ai<br>大模型统一 API 层"]:::layer1
        chord["chord<br>跨进程对象运行时"]:::layer1
    end

    %% Level 0: 基础能力层
    subgraph L0 ["底层基础包 (Level 0: 基础设施)"]
        codemode["codemode<br>QuickJS WASM 沙箱"]:::layer0
        mcp["mcp<br>MCP 协议客户端"]:::layer0
        tui["tui<br>差分终端 UI 框架"]:::layer0
        schema["schema<br>JSON 校验与类型推导"]:::layer0
        telemetry["telemetry<br>遥测指标"]:::layer0
    end

    %% 连线：使用方 --> 被依赖方
    coding-agent --> agent
    coding-agent --> ai
    coding-agent --> codemode
    coding-agent --> mcp
    coding-agent --> tui

    env --> chord
    env --> durable

    agent --> ai
    agent --> schema

    durable --> chord
    durable --> ai
    durable --> codemode
    durable --> schema
    durable --> telemetry

    chord --> schema
    chord --> telemetry

    ai --> schema
    ai --> telemetry
```

### 5. 思考题解答

#### 问题 1：根目录与子模块中的 `npm run build` 分别读取什么配置、执行什么工作？

子模块执行`npm run build`：读取当前子包的 package.json脚本字段、tsconfig.build.json；绝大多数包调用`tsc -p tsconfig.build.json`编译 TypeScript，输出 dist 目录 JS 文件与 d.ts 类型声明；其中 ai 包会额外先执行`generate‑models`元数据生成脚本；coding‑agent 编译之后执行打包脚本，生成 CLI 可执行程序。

根目录执行`npm run build`：读取根目录`package.json`脚本与 pnpm‑workspace.yaml 工作区配置；按照依赖拓扑排序，自动按顺序调用各个子包的 build 脚本，保证被依赖模块优先构建，完成整个 monorepo 全部包批量编译。

#### 问题 2：构建顺序和模块依赖有什么关系？相邻构建的模块是否一定互相依赖？

构建顺序必须遵循依赖拓扑序：被依赖的模块优先构建，依赖别人的模块后置构建，防止编译阶段找不到依赖模块的编译产物。

相邻构建的模块不一定互相依赖。拓扑排序仅保证 “A 依赖 B，则 B 排在 A 前面”；两个相邻的模块可能不存在任何调用关系，只是排序位置挨在一起。

#### 问题 3：选择一条涉及至少三个模块的依赖路径，说明这些模块如何分工。

示例路径：`coding‑agent → ai → schema`

- schema（基础设施层）：定义 JSON 校验规则，统一 AI 工具调用、消息的数据类型，提供类型约束；
- ai（核心引擎层）：基于 schema 的类型定义，封装各大 LLM 接口，处理流式返回、工具调用、token 统计，屏蔽不同大模型 API 差异；
- coding‑agent（上层应用入口）：引用 ai 模块大模型能力，叠加终端 UI、文件读写、shell 执行工具，封装成可供用户直接使用的编码 CLI 程序。

