---
title: "Claude Code 接入国产模型：百炼 Token Plan 配置与踩坑记录"
date: 2026-12-17
summary: "Claude Code 接入国产模型：百炼 Token Plan 配置与踩坑记录"
category: agent-engineering
tags: [notes, "tokenplan"]
source_project: "TokenPlan"
source_path: "/home/robin/Storage/Project/TokenPlan/docs/2026-12-17-claude-code-domestic-model-config.md"
synced_at: "2026-12-17T17:23:43+08:00"
---

# Claude Code 接入国产模型：百炼 Token Plan 配置与踩坑记录

## 背景

Claude Code 默认连接 Anthropic 官方 API，需要官方账号与密钥，官方通道在国内网络环境下也不易直达。阿里云百炼的 Token Plan 提供了 Anthropic 协议兼容端点，可以让 Claude Code 直接驱动 Qwen、GLM、DeepSeek 等国产模型。

本文记录本机（Claude Code 原生安装版 2.1.351）接入百炼 Token Plan 时改过的配置：每项为什么改、解决什么问题，以及过程中发现的坑。所有改动都在 `~/.claude/settings.json`，文中密钥已脱敏。

## 一、把请求指向兼容端点

```json
"env": {
  "ANTHROPIC_BASE_URL": "https://token-plan.cn-beijing.maas.aliyuncs.com/apps/anthropic",
  "ANTHROPIC_AUTH_TOKEN": "sk-sp-****************（已脱敏）"
}
```

为什么改：Claude Code 的模型请求走 Anthropic Messages 协议，中转端点只要实现同一协议，改 `ANTHROPIC_BASE_URL` 就能切换后端，CLI 本身不需要任何修改。`ANTHROPIC_AUTH_TOKEN` 填百炼 Token Plan 的密钥（`sk-sp-` 前缀），不是 Anthropic 密钥。

一个关键认知：**中转只代理模型 API 流量**。Claude Code 还有一批走官方通道的流量——自动更新、WebFetch 预检等——它们不经过 `ANTHROPIC_BASE_URL`。后面的问题大多源于这个区别。

## 二、直接选择国产模型，不走 Claude 映射

```json
"model": "qwen4-max",
"modelPicker": {
  "options": [ "……16 个国产模型选项……" ],
  "replaceBuiltInOptions": true
}
```

为什么改两处：

- 默认模型 ID 是 Claude 模型，中转端点上不存在，请求直接报 400 `Model not exist`。所以 `model` 必须直接指定中转实际提供的模型。
- 内置 `/model` 菜单列的是 Claude 模型，选哪个都会报错。`replaceBuiltInOptions: true` 把菜单整体替换为百炼实际可用的模型。

这是之前一轮配置（codex 协助）时定下的做法：**关闭内置 Claude 模型菜单/映射，直接选择国产模型使用**，不引入 Claude 别名到国产模型的映射层。菜单里列什么，就是实际能用什么。

当前菜单共 16 项：auto、qwen4-max、qwen3.8-max、qwen3.8-flash、qwen3.7-max、qwen3.7-plus、qwen3.6-flash、glm-5.2、glm-5.3、glm-5.4、deepseek-v4-pro、deepseek-v4-pro-0813、deepseek-v4-flash-0731、deepseek-v4.1-flash、deepseek-v4.1-flash-1017、deepseek-v4.1-flash-1214。

## 三、自动更新失败："Auto-update failed · Run claude doctor"

现象：配好国产端点后，每次启动状态栏都出现这一行提示。

原因：本机是原生安装（二进制位于 `~/.local/share/claude/versions/` 下），自动更新器从 Anthropic 官方发布通道下载新版本。这个通道与 `ANTHROPIC_BASE_URL` 无关——中转只代理模型请求。当前网络访问不到官方通道，更新失败，于是反复提示。它**不影响模型调用和正常使用**，只是更新器自身失败。

解决：在 `env` 中加一行，彻底关闭自动更新器：

```json
"DISABLE_AUTOUPDATER": "1"
```

`env` 在会话启动时加载，重启 claude 后生效，提示消失。

以后升级改为手动：

- `claude update`（需要能访问官方通道，必要时先开代理）；
- 或改用 npm 版本走国内镜像安装：`npm i -g @anthropic-ai/claude-code --registry=https://registry.npmmirror.com`。

## 四、排查中发现的两个坑（截至发文尚未落地修复）

### 4.1 skipWebFetchPreflight 写错了位置

WebFetch 抓取网页前会做一次 blocklist 预检，预检访问 Anthropic 服务，在受限网络下同样会失败；`skipWebFetchPreflight: true` 用于跳过它。

坑在于：这是一个**顶层设置项**，却被写进了 `env` 块——那样只会设置一个同名环境变量，设置本身不生效。正确写法是移到 JSON 顶层：

```json
{
  "skipWebFetchPreflight": true,
  "env": { "……": "……" }
}
```

### 4.2 后台子代理报 "Model not exist"

现象：主会话一切正常，但派发后台子代理（subagent）立刻报 400 `Model not exist`，请求里的模型是 `claude-haiku-5-5`。

原因：子代理默认使用 Claude 的小模型，这个请求不经过 `/model` 菜单的选择。"直接选择模型"的方式只覆盖主会话的模型选择，覆盖不到这类内置默认模型 ID，而中转上没有对应模型。

这是"直接选择、不做映射"方式的一个盲点。修复方向有两个：

- 用 `modelOverrides` 把 Claude 模型 ID 映射到中转模型，例如 `"claude-haiku-5-5": "qwen3.6-flash"`——但这会重新引入映射层，与既定的直接选择方式冲突，需要权衡；
- 或者给子代理单独指定可用模型（agent 定义中的 model 字段），不动全局映射。

## 五、其他配套项

- `CLAUDE_CODE_AUTO_MODE_SERVER: "0"`：auto mode 的部分能力依赖 Anthropic 服务端，第三方端点不提供，置 0 关闭。
- `autoMode` 下的 allow/soft_deny 规则是本机 auto mode 的授权描述，与接入无关。

## 汇总

| 配置项 | 值 | 解决的问题 |
|---|---|---|
| `env.ANTHROPIC_BASE_URL` | 百炼 Token Plan 兼容端点 | 官方 API 不可达、无官方账号 |
| `env.ANTHROPIC_AUTH_TOKEN` | `sk-sp-…`（脱敏） | 中转鉴权 |
| `model` | `qwen4-max` | 默认 Claude 模型在中转上不存在 |
| `modelPicker` + `replaceBuiltInOptions` | 16 个国产模型 | `/model` 菜单列出不可用的 Claude 模型 |
| `env.DISABLE_AUTOUPDATER` | `"1"` | 官方更新通道不可达导致反复报错 |
| `env.CLAUDE_CODE_AUTO_MODE_SERVER` | `"0"` | 服务端组件不可用 |

一句话总结：协议兼容意味着只需改端点、密钥、模型列表三件事；其余都是把依赖官方通道、在受限网络下不可用的功能关掉。排查时先分清"模型 API 流量"和"官方通道流量"——中转只管前者。
