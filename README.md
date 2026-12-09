# Optimized AGENTS Package

这是从原始大体积 `AGENTS.md` 拆分并持续演进的工程化 Agent 规则模板。

## 全局配置

本包新增根目录 `agents_global.md`，用于用户级 / 工具级全局配置。建议：

1. 将 `agents_global.md` 放入全局 instructions 或全局 Agent 配置。
2. 将本包其余内容（`AGENTS.md`、`.agent/`）放入具体项目根目录；**复制到业务项目时跳过 `original/` 目录**，避免历史大文件干扰搜索与索引。
3. 全局配置只负责稳定偏好、高效工具纪律和索引；项目内 `AGENTS.md`、`.agent/docs/ai-instructions/`、`.agent/memory/` 保存项目专用规则与上下文。

这样可以避免把嵌入式、Linux 驱动、AI、数据、DevOps、安全等长规则全部塞进全局上下文，同时防止项目记忆无限膨胀拖慢响应。

## 使用方式

1. 将 `AGENTS.md`、`.agent/`（以及按需复制 `.vscode/settings.example.json` 重命名为 `.vscode/settings.json`）放入项目根目录（跳过 `original/`）。
2. 保留根目录 `AGENTS.md` 作为 Agent 入口。
3. 在 `.agent/memory/project.md` 的 `## 一键自检闭环命令` 中填入本仓库真实构建/单测命令；日常记忆触及阈值时 Agent 会自动无损归档至 `.agent/memory/archive/`。
4. 详细规则放在 `.agent/docs/ai-instructions/`，通用工程工作流放在 `.agent/skills/`，由 `AGENTS.md` 按需引用。

## 结构

```text
agents_global.md
AGENTS.md
.vscode/
  settings.example.json    # 通用搜索与文件监听排除模板（按需启用）
.agent/
  docs/
    ai-instructions/
      common.md
      mcp.md
      embedded-hardware.md
      linux-kernel-driver.md
      commands.md
      interdisciplinary.md
      roles/
        systems-engineer.md
        fullstack-architect.md
        ai-ml-engineer.md
        data-engineer-analyst.md
        algorithm-numerical-engineer.md
        research-engineering.md
        product-requirements.md
        devops-sre.md
        security-privacy.md
        technical-writing-knowledge.md
        c-cpp-codestyle.md
        code-reviewer.md
  memory/
    README.md
    project.md
    requirements.md
    decisions.md
    progress.md
    issues.md
    hardware.md
    linux.md
    notes.md
    archive/               # 自动归档区（默认不读取，按需创建）
  skills/
    pcb-hardware-engineer/
      skill.md
    pr-self-review/
      skill.md             # 变更对抗自审、一键门禁与干净 Commit 规范
    spec-to-adr/
      skill.md             # L3 复杂需求澄清 → 方案对比 → ADR 沉淀
original/                  # 拆分前历史备份，仅模板仓留存
```

## 设计目标

- **低上下文与低延迟**：控制 `AGENTS.md` 与常驻记忆体积，引入**自动瘦身归档**与**内置工具优先 / 只读并行 / 整段读取**约束，避免记忆膨胀和串行/Shell 冷启动拖慢编码速度。
- **高工程交付质量**：通过任务复杂度分级、纯逻辑宿主可测性（Host-Testable Design）、独立对抗性评审（`roles/code-reviewer.md`）、架构 ADR（`systems-engineer.md`）与实战产品分析框架（`product-requirements.md`）提升代码、架构与产品能力。
- **按需加载**：将嵌入式、硬件、Linux 驱动、跨学科角色与 PCB Skill（`.agent/skills/pcb-hardware-engineer/skill.md`）拆为按需读取模块，避免无关规则污染上下文。

## 跨学科与专项角色清单

位于 `.agent/docs/ai-instructions/roles/`，由 `.agent/docs/ai-instructions/interdisciplinary.md` 索引：

- `code-reviewer.md`：独立代码审查与质量门禁顾问
- `c-cpp-codestyle.md`：C / C++ 命名与格式化规范
- `systems-engineer.md`：系统工程师（边界、不变量、状态机、ADR）
- `fullstack-architect.md`：全栈软件架构师（契约、数据一致性、性能）
- `product-requirements.md`：产品与需求分析伙伴（范围/非目标、全路径异常、AC）
- `ai-ml-engineer.md`：AI / 机器学习工程顾问
- `data-engineer-analyst.md`：数据工程与分析顾问
- `algorithm-numerical-engineer.md`：算法与数值计算工程师
- `research-engineering.md`：科研工程化顾问
- `devops-sre.md`：DevOps / SRE 顾问
- `security-privacy.md`：安全与隐私工程顾问
- `technical-writing-knowledge.md`：技术写作与知识管理顾问
