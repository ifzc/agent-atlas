# Agent Atlas · Agent 技术演进

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

一份适合自学、课堂演示和录屏的中文交互讲义。沿着 2023 年 Auto-GPT 走红到 2025 年末长任务实践的时间线，用 13 个章节和二维流程图解释 Agent 怎样调用工具、管理状态、在中断后继续工作。

[在线课程目录](https://ifzc.github.io/agent-atlas/) · [章节与参考资料](./lib/agent-history.ts) · [交互组件](./components/agent-history.tsx)

## 从一个任务看懂这条时间线

假设要让 Agent 查资料并写一份报告。可以带着下面四个问题阅读，也可以从总览开始顺序播放。

| 想解决的问题 | 可以重点看的章节 |
| --- | --- |
| 怎样搜索、调用工具、观察结果并继续行动？ | ReAct / Auto-GPT、LangChain、Function Calling |
| 怎样引用外部数据、检查结果是否可靠？ | LlamaIndex 数据 Agent、LangSmith 追踪与评估 |
| 怎样分工协作、决定下一步，并在中断后恢复？ | AutoGen、LangGraph、检查点与恢复 |
| 怎样连接外部服务、复用经验并维持长任务？ | MCP、Deep Agents、Skills、Harness |

每章列出问题、关键能力、适用边界和原始资料。时间轴按章节等距展示，部分资料会回溯至 2022 年。图中的流程用来讲解架构，运行页面无需模型密钥，也不会启动实际的 Agent 任务。

## 演示控制

| 操作 | 快捷键或入口 |
| --- | --- |
| 切换章节 | `←` / `→` 或底部时间轴 |
| 回到总览 / 跳到最后 | `Home` / `End` |
| 播放或暂停 | 空格或播放按钮，每章可选 30、45、60 秒，默认 45 秒 |
| 切换全屏 | `F` |
| 查看讲稿与出处 | 「讲解提示」和「参考资料」 |

自动播放不含配音。手动切章、打开参考资料或切换浏览器标签页会暂停播放。系统开启「减少动态效果」后，章节淡入和时间轴平滑滚动会关闭。

## 本地运行

使用 Node.js 22.13 或更高版本，在仓库根目录执行以下命令。

```sh
npm ci
npm run dev -- --host 127.0.0.1 --port 3000
```

打开 [本地讲义](http://127.0.0.1:3000/)。默认分支展示技术演进讲义，线上课程目录由独立的 `gh-pages` 分支提供。

## 补充内容或纠错

在 [章节数据](./lib/agent-history.ts) 中修改节点、讲解提示和来源。涉及时间点时请附原始论文、公告或版本记录，区分概念提出、项目发布和广泛采用的时间。交互逻辑在 [AgentHistory](./components/agent-history.tsx)，版式在 [history.css](./app/history.css)。

```sh
npx tsc --noEmit
npm run lint
npm run build
```

修改交互后请检查键盘切章、播放暂停和窄屏下的流程图。

## 开源协议

本项目代码采用 [MIT 许可证](./LICENSE)。
