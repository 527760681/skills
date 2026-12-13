---
name: how
description: 用于"X 是怎么工作的"、改代码前的代码走读，以及摆放/归属/分层问题（"这个应该放哪"、"哪个 package 负责这个"、"这是不是正确的层"）。解释子系统架构、运行时流程、入门心智模型。动机类问题用 why。
disable-model-invocation: true
---

# How

探索代码库，回答"X 是怎么工作的？"这类问题。

如果范围不明确，先说明你的理解再探索。用户可以纠正方向。

## 1. 解释

派一个只读的 general-purpose 子代理，一次完成探索和解释：Cursor 里用 `Task`（`subagent_type: generalPurpose`、`readonly: true`），Claude Code 里用 `Agent`（`subagent_type: general-purpose`），OpenCode 里用 `task`（`subagent_type: general`），Codex 里用 `spawn_agent`。如果你的 harness 没有子代理工具（比如不带扩展的 Pi），就自己完成探索和写作。把用户的问题和下面这段 brief 交给它：

> 你要为一位资深工程师写一份架构说明。探索代码库，写出一份让不熟悉这个领域的资深工程师读完就能建立扎实心智模型的说明。他们应该能理解架构到足以自信地开始在其中工作。你对代码库只有只读权限。

## 2. 呈现

呈现子代理的输出。可以做轻量的清晰度或上下文编辑。不要大幅重写。
