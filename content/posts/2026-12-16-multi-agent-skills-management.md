---
title: "多 AI Coding Agent 的 Skill 统一管理方案与盘点"
date: 2026-12-16
summary: "多 AI Coding Agent 的 Skill 统一管理方案与盘点"
category: agent-engineering
tags: [notes, "project"]
source_project: "Project"
source_path: "/home/robin/.gemini/antigravity/brain/aa7179ff-9758-403f-92e9-f8551737c309/scratch/multi-agent-skills-management.md"
synced_at: "2026-12-16T16:05:12+08:00"
---

# 多 AI Coding Agent 的 Skill 统一管理方案与盘点

在日常开发环境中同时使用多个 AI Coding Agent（例如 Antigravity App/CLI、Codex、Claude Code、Qwen Code、Qoder / Qoder-CN、OpenCode、ZCode、Gemini CLI、GitHub Copilot CLI、Continue、DSH 等）时，Skill 很容易随着各自安装、复制和迁移逐渐失控。本文记录当前工作站上落地的 Skill 统一治理方案、核心同步工具机制、公共 Skill 清单，以及各 Agent 独有内置/插件 Skill 的边界盘点。

---

## 一、背景与要解决的问题

治理前，各 Agent 的 `skills/` 目录主要存在四类典型问题：

1. **多份实体副本导致内容漂移**：同一个通用 Skill（如 `pdf`、`marp-presentation-generator`、内核排障类 Skill）同时以实体目录的形式存在于 `~/.codex/skills/`、`~/.claude/skills/`、`~/.qoder-cn/skills/` 等多个目录，在一处修改后其他端不会同步。
2. **多跳软链与错误指向**：部分目录（如 `~/.zcode/skills/`、`~/.gemini/antigravity-cli/skills/`）中的软链指向了 `~/.codex/skills/` 或 `~/.gemini/config/skills/`，形成二次跳转；`~/.dsh/skills/` 甚至把软链指向了镜像副本目录 `~/.cc-switch/skills/`。
3. **旧备份与残留副本污染扫描列表**：历史备份目录（如 `*.backup-*`）或项目工作区残留的 `.agents/skills/` 会被 Agent 当作有效 Skill 扫描加载；尤其是**工作区级 `.agents/skills/` 优先级高于全局配置**，一旦工作区存在过期副本就会静默覆盖全局最新版。
4. **命名歧义与同类工具竞争**：例如原 `codex-doc-sync` 带有特定客户端前缀，容易误导其他 Agent 或让人误以为只管 Codex；两个覆盖同类能力但权限通道不同的 Skill 并存时，容易在触发阶段互相竞争。

---

## 二、统一管理方案设计

核心思路可以概括为：**单一真相源（SSOT）+ 直接单跳软链 + 自动扫描同步 + 原生插件隔离**。

### 1. 目录分层与真相源

- **公共个人/团队 Skill 规范源（SSOT）**：`~/.agents/skills/<skill_name>/`
  - 所有跨 Agent 共享的 Skill 统一保存在此，作为唯一编辑与维护入口。
- **软链分发目标（14 个 Agent 目录）**：
  - 所有支持符号链接的客户端目录均通过**直接 1-hop 绝对软链**指向 `~/.agents/skills/<skill_name>`（AGY、Codex 等同时扫描多个路径的客户端会按 `realpath` 自动去重）：
    - Antigravity 全局：`~/.gemini/config/skills`
    - Antigravity CLI：`~/.gemini/antigravity-cli/skills`
    - Antigravity App：`~/.gemini/antigravity/skills`
    - Gemini CLI：`~/.gemini/skills`
    - Codex（CLI & Desktop App）：`~/.codex/skills`
    - Claude Code：`~/.claude/skills`
    - Qwen Code：`~/.qwen/skills`
    - Qoder：`~/.qoder/skills`
    - Qoder-CN：`~/.qoder-cn/skills`
    - OpenCode：`~/.config/opencode/skills`
    - ZCode（CLI & App）：`~/.zcode/skills`
    - GitHub Copilot CLI：`~/.copilot/skills`
    - Continue：`~/.continue/skills`
    - DSH：`~/.dsh/skills`
- **物理镜像目标（1 个）**：`~/.cc-switch/skills`
  - 对需要物理目录的工具使用 `shutil.copytree(..., symlinks=True)` 做镜像拷贝（`symlinks=True` 可完整保留如 `node_modules/.bin/*` 的内部相对软链）。
- **平台自带与插件 Skill（原地保留，不混入同步）**：
  - 各 Agent 自带的系统 Skill（如 Codex `.system/`、AGY `builtin/skills/`）与插件商店 Skill（如 AGY `plugins/*/skills/`）继续由对应客户端或插件管理器维护，与公共 Skill 严格分层。

### 2. 自动化同步工具：`sync-agent-skills`

同步入口脚本位于 `~/.local/bin/sync-agent-skills`，核心机制如下：

1. **自动发现（Auto-Discovery）**：启动时自动扫描 `~/.agents/skills/` 下所有包含 `SKILL.md` 的非软链子目录，不再手写硬编码名单。新增 Skill 只需把目录放入 `~/.agents/skills/` 后执行同步即可。
2. **强制单跳直链校验**：通过 `is_direct_symlink()` 检查 `os.readlink(dest)` 是否直接等于 `~/.agents/skills/<name>`。任何相对软链、二次跳转软链或历史实体副本都会被自动替换为直接绝对软链。
3. **局部作用域支持（`SCOPED_SHARED_SKILLS`）**：支持配置仅分发给特定 Agent 的共享 Skill，避免不必要的上下文注入。
4. **退役清单与清理（`RETIRED_SKILLS` + `--prune`）**：
   - 已下线或更名的 Skill 记入 `RETIRED_SKILLS`，每次同步自动从全部目标目录清除；
   - `--prune` 会额外清理断链以及 `~/.cc-switch/skills/` 中已不属于当前 SSOT 的多余镜像目录。
5. **只读巡检（`--check`）**：不修改任何文件，逐端校验软链与镜像数量及状态。
6. **辅助 CLI 入口统一管理**：顺带维护 `~/.local/bin/` 下由特定 Skill 提供的 CLI 入口链接权限与指向。

### 3. 日常维护工作流（SOP）

```bash
# 1. 新增或更新 Skill：只在 ~/.agents/skills/<skill-name>/ 编辑或放置
# 2. 全量同步并清理无效/多余项
sync-agent-skills --prune

# 3. 日常巡检所有 Agent 是否对齐
sync-agent-skills --check

# 4. 彻底退役某个 Skill：
#    a) 将名称加入 ~/.local/bin/sync-agent-skills 的 RETIRED_SKILLS
#    b) 删除 ~/.agents/skills/<skill-name>
#    c) 执行 sync-agent-skills --prune && sync-agent-skills --check
```

---

## 三、当前公共 Skills 清单（共 24 个）

以下 24 个 Skill 由 `~/.agents/skills/` 统一维护，全部 15 个目标（14 个软链端 + 1 个镜像端）严格保持一致。

### 1. 研发流程与内网协作工具（8 个）

| Skill 名称 | 用途说明 |
|---|---|
| `gateway-mcp` | 通过 Gateway MCP 操作托管测试设备、申请临时权限、排队与核验任务 |
| `bugzilla-intranet` | 唯一 Bugzilla Skill：常规待办/大附件走 MCP，扩展检索/历史/合法值与人工确认写操作走 `bugzilla-cli` |
| `infra-gerrit` | 通过 Gateway MCP 查询 Gerrit 补丁、核对 diff/评审讨论并按指令送审 |
| `redmine-query` | 内网 Redmine 只读查询与附件下载（经 `redmine-get` 执行） |
| `redmine-write` | 内网 Redmine 建单/改单（经 `redmine-cli` 执行，强制人工确认） |
| `code-server-repos` | 部门代码/构建服务器仓库路径、远程地址、典型分支及使用纪律地图 |
| `opencloudos-sync` | Deepin / 上游内核补丁向 OpenCloudOS Kernel 同步、审计、构建与 PR 提交流程 |
| `weekly-report-writer` | 按个人手写工程口吻生成/整理中文周报与日报（基于近年真实周报校准） |

### 2. 通用内核与嵌入式开发（10 个）

| Skill 名称 | 用途说明 |
|---|---|
| `linux-kernel-driver-dev` | Linux 内核驱动 probe/remove、时钟、电源、DMA、IRQ 与并发故障定位 |
| `kernel-bisect-and-regression` | 内核跨版本回归隔离与 `git bisect` 自动化验证规范 |
| `device-tree-and-dtb` | DTS/DTSI/Overlay 与 DTB 运行时调试与排障 |
| `dt-binding-and-upstreaming` | DT Binding YAML Schema 与上游友好型补丁拆分规范 |
| `embedded-linux-bringup` | 嵌入式板卡 Bring-up 分阶段（ROM/SPL/U-Boot/Kernel/Rootfs）排障 |
| `uboot-and-boot-debug` | U-Boot、SPL、启动脚本、环境变量、FIT 镜像与内核交接排查 |
| `mdio-phy-and-ethernet-debug` | MDIO/PHY/MAC、RGMII/RMII 时序、复位与嵌入式以太网 Bring-up |
| `openocd-jtag-gdb-debug` | OpenOCD + JTAG/SWD + GDB 硬件辅助调试、复位暂停与符号核对 |
| `schematic-datasheet-analysis` | 从原理图、Datasheet、Pinmux 表提取软硬件接口与引脚约束 |
| `yocto-buildroot-workflow` | Yocto 与 Buildroot 镜像、配方、Layer 与构建产物排查 |

### 3. 文档、演示与博客同步（6 个）

| Skill 名称 | 用途说明 |
|---|---|
| `doc` | DOCX 创建、编辑与渲染核验（`python-docx` + 可视化页面检查） |
| `pdf` | PDF 文本提取、生成与逐页渲染校验（`reportlab` / `pdfplumber` / `pypdf`） |
| `slides` | 基于 PptxGenJS 的可编辑 PPTX 制作及溢出/字体检测工具集 |
| `editable-presentation-export` | Markdown 一键导出可编辑 PPTX/PDF（内置 `md_to_editable_pptx.js`） |
| `marp-presentation-generator` | Marp Markdown 技术幻灯片生成 |
| `blog-doc-sync` | 技术文档/笔记发布到博客 Git 仓库或原位更新历史文章（由原 `codex-doc-sync` 更名） |

---

## 四、各 Agent 独立（独有 / 内置 / 插件）Skills 盘点

### 1. Codex 独有（`~/.codex/skills/.system/`，共 7 个）

由 Codex 自身系统目录维护，用于 Codex 的元能力与自身生态工作流：
- `create-statusline`
- `imagegen`
- `match-settings-to-the-task`
- `openai-docs`
- `review-agent`
- `skill-creator`
- `skill-installer`

### 2. Antigravity（AGY App & AGY CLI）独有

#### (1) 应用内置 Skills
- **AGY App 内置**（`~/.gemini/antigravity/builtin/skills/`，共 **20 个**）：
  `agy-customizations`、`antigravity_guide`、`automation`、`conversations`、`document_deliverables`、`generative_ui`、`mcp-app-development`、`migrate-agent-settings`、`migrate-workflows`、`native_swarm`、`native_swarm_coordination`、`native_swarm_sizing`、`permissioned-github`、`plugin`、`run-workflow`、`swarm_monitor`、`swarm_narrator`、`swarm_pane`、`theme`、`ui-plugin-navigation`
- **AGY CLI 内置**（`~/.gemini/antigravity-cli/builtin/skills/`，共 **16 个**）：
  与 App 内置相比少了 `document_deliverables`、`native_swarm_coordination`、`native_swarm_sizing`、`theme` 4 项，其余 16 项一致。

#### (2) 插件市场 Skills（`~/.gemini/config/plugins/*/skills/`，共 47 个）

按已安装插件归类：
- **`android-cli-plugin`（3 个）**：`compose-preview`、`device-hub`、`references`
- **`chrome-devtools-plugin`（7 个）**：`a11y-debugging`、`chrome-devtools`、`cookie-debugging`、`debug-optimize-lcp`、`inspect-in-devtools`、`memory-leak-debugging`、`troubleshooting`
- **`cloudflare`（24 个）**：`agents-sdk`、`artifacts`、`basin`、`cf-cli`、`cloudflare`、`cloudflare-app-bootstrap`、`cloudflare-email-service`、`cloudflare-one`、`cloudflare-one-migrations`、`durable-objects`、`flagship`、`frameworks-on-cloudflare`、`gateway-workers`、`k2`、`nextjs-on-cloudflare`、`sandbox-migrate-to-next`、`sandbox-next`、`sandbox-stable`、`turnstile-spin`、`web-perf`、`workers-best-practices`、`workers-development`、`workers-profiling`、`wrangler`
- **`gdrive`（1 个）**：`gdrive`
- **`notion`（12 个）**：`notion-build-my-engineering-wiki`、`notion-create-my-team-handbook`、`notion-database-designer`、`notion-knowledge-capture`、`notion-meeting-prep`、`notion-organize-my-semester`、`notion-plan-marketing-campaigns`、`notion-research-documentation`、`notion-set-up-my-project`、`notion-setup`、`notion-spec-to-implementation`、`notion-weekly-project-digest`

### 3. 其余 Agent 目录状态

- **Claude Code**（`~/.claude/skills/`）
- **Qwen Code**（`~/.qwen/skills/`）
- **Qoder**（`~/.qoder/skills/`）与 **Qoder-CN**（`~/.qoder-cn/skills/`）
- **OpenCode**（`~/.config/opencode/skills/`）
- **ZCode**（`~/.zcode/skills/`）
- **GitHub Copilot CLI**（`~/.copilot/skills/`）
- **Continue**（`~/.continue/skills/`）
- **DSH**（`~/.dsh/skills/`）
- **Gemini CLI**（`~/.gemini/skills/`）
- **CC-Switch**（`~/.cc-switch/skills/`）

以上客户端在各自的 `skills/` 目录层已**完全与 24 个公共 Skill 对齐，无独立冗余副本**。其中部分客户端通过自带插件市场（如 Qoder-CN、ZCode、Claude 各自启用的扩展插件）提供的扩展能力由客户端内部机制管理，不放在上述 `skills/` 目录中。

---

## 五、治理与实践总结

1. **只保留一套可编辑真源**：任何跨端 Skill 的增删改都在 `~/.agents/skills/` 进行，并用 `sync-agent-skills` 分发，彻底消除副本漂移与多跳软链。
2. **严控工作区级旧副本**：由于项目目录内的 `.agents/skills/` 会覆盖全局配置，迁移或升级全局 Skill 时需同步核查对应工作区是否残留过时版本。
3. **同类能力只留一个主入口**：当已有融合了本地扩展能力与安全护栏的 Skill（如 `bugzilla-intranet`）时，及时退役功能重叠的同类 Skill，避免触发竞争。
4. **保持命名中立与内容校准**：面向多端复用的 Skill 应以功能命名（如将 `codex-doc-sync` 更名为 `blog-doc-sync`），避免绑定单个客户端名称；风格类 Skill（如 `weekly-report-writer`）定期对照最新手写样本校准，能显著提升输出质量。
