<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-Skill-7c3aed?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIj48cGF0aCBkPSJNMTMuODI4IDEwLjE3MmE0IDQgMCAwMC01LjY1NiAwbC00IDRhNCA0IDAgMTA1LjY1NiA1LjY1NmwxLjEwMi0xLjEwMU0xMC4xNzIgMTMuODI4YTQgNCAwIDAwNS42NTYgMGw0LTRhNCA0IDAgMDAtNS42NTYtNS42NTZsLTEuMSAxLjEiLz48L3N2Zz4=&logoColor=white" alt="Claude Code Skill" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=for-the-badge" alt="PRs Welcome" />
</p>

<h1 align="center">Industry Chain Chart</h1>
<h3 align="center">产业链全景图谱生成器 · 飞书多维表格版</h3>

<p align="center">
  <strong>一句话生成专业级产业链全景图谱 + 飞书多维表格。</strong><br/>
  输入任意产业名称或公司名称，AI 自动完成产业链解构、数据填充、可视化渲染、高清截图，<br/>
  并同步创建飞书多维表格，支持筛选、分组、导出分析。
</p>

<p align="center">
  <code>main</code> 分支 → 基础版（纯图谱 PNG）&nbsp;&nbsp;|&nbsp;&nbsp;<code>feishu</code> 分支 → 飞书增强版（图谱 + 多维表格）
</p>

<p align="center">
  <a href="https://chain.hiic.ai">Web App</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#examples">Examples</a> ·
  <a href="#how-it-works">How It Works</a>
</p>

---

<p align="center">
  <img src="./assets/demo-ai-industry-chain.png" alt="人工智能产业链全景图谱" width="100%" />
  <br/>
  <em>示例：人工智能产业链全景图谱 — 3 大环节 · 14 个子领域 · 45+ 细分方向 · 500+ 企业</em>
</p>

---

## What is this?

**Industry Chain Chart** 是一个 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 自定义技能（Skill），让你在终端中用一句话生成专业的产业链全景图谱。

它不依赖任何外部 API 或数据库 —— Claude 本身就是产业分析师，直接生成结构化的产业链数据，渲染为高质量 HTML，并通过 Playwright 截图输出高清 PNG。

**核心特点：**

- **零依赖**：纯 HTML/CSS/JS 渲染，无 React、无 Node 框架、无外部数据源
- **一句话触发**：`/industry-chain-feishu 半导体` 即可生成完整图谱 + 飞书多维表格
- **专业级输出**：3x 高清分辨率，靛蓝/青色/琥珀三段渐变配色，适合直接用于报告和演示
- **深度覆盖**：每个图谱包含 3 大环节 → 10-15 个子领域 → 30-50 个细分方向 → 500+ 家企业
- **飞书打通**：自动创建飞书多维表格，按产业环节科学排布，支持筛选、分组、导出 Excel

---

## Quick Start

### 前置条件

- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) 已安装
- Node.js 18+ 和 Playwright（用于截图）

### 安装

1. **克隆到 Claude Code Skills 目录：**

```bash
# 创建 skills 目录（如果不存在）
mkdir -p ~/.claude/skills

# 基础版（纯图谱）
git clone https://github.com/liusai0820/industry-chain-chart.git ~/.claude/skills/industry-chain-chart

# 飞书增强版（图谱 + 多维表格）
git clone -b feishu https://github.com/liusai0820/industry-chain-chart.git ~/.claude/skills/industry-chain-feishu
```

2. **安装 Playwright（如果未安装）：**

```bash
npx playwright install chromium
```

3. **配置飞书凭证（仅飞书版需要）：**

```bash
# 设置飞书应用凭证（从飞书开放平台获取）
export FEISHU_APP_ID="your_app_id"
export FEISHU_APP_SECRET="your_app_secret"
```

> 需要在[飞书开放平台](https://open.feishu.cn)创建自建应用，并开启 `bitable:app` 权限。

4. **开始使用：**

在任意项目中启动 Claude Code，输入：

```
# 基础版 — 只生成图谱 PNG
/industry-chain-chart 人工智能

# 飞书版 — 生成图谱 PNG + 飞书多维表格
/industry-chain-feishu 人工智能
```

等待生成完成，图谱保存到桌面，多维表格链接直接返回。

---

## Examples

### 输入示例

| 输入类型 | 示例 | 映射结果 |
|---------|------|---------|
| 产业名称 | `半导体` | 半导体产业链 |
| 完整名称 | `新能源汽车产业链` | 新能源汽车产业链 |
| 公司名称 | `宁德时代` | 动力电池产业链 |
| 英文公司 | `NVIDIA` | AI 芯片产业链 |
| 产品名称 | `问界M9` | 智能电动汽车产业链 |
| 技术名称 | `ChatGPT` | 人工智能产业链 |

### 输出效果

每个图谱包含：

```
产业链图谱 + 飞书多维表格已生成：

📊 图谱
- 图片：~/Desktop/半导体产业链全景图谱.png  (2-3MB, 高清)
- HTML：~/Desktop/半导体产业链全景图谱.html  (可浏览器打开编辑)
- 包含 3 个主要环节、12 个子环节、40 个细分领域、约 480 家企业

📋 飞书多维表格（feishu 分支）
- 链接：https://xxx.feishu.cn/base/xxx
- 已写入 480 条公司记录，按产业环节分组排布
- 可直接在飞书中筛选、分组、导出 Excel
```

### 图谱结构

```
产业链全景图谱
├── 上游：基础设施与核心元器件          ← 靛蓝渐变
│   ├── 子领域 A
│   │   ├── 细分方向 1 → 10-12 家企业
│   │   ├── 细分方向 2 → 10-12 家企业
│   │   └── ...
│   ├── 子领域 B
│   └── ...（3-5 个子领域）
│
│   ▼ 流向指示
│
├── 中游：核心制造与集成                ← 青色渐变
│   └── ...（3-5 个子领域）
│
│   ▼ 流向指示
│
└── 下游：终端应用与服务                ← 琥珀渐变
    └── ...（3-5 个子领域）
```

---

## How It Works

```
          ┌──────────────────┐
          │  用户输入 Query   │
          │  "半导体"         │
          └────────┬─────────┘
                   │
          ┌────────▼─────────┐
 STEP 1   │  解析输入类型     │  产业名 / 公司名 / 产品名
          │  确定产业链名称   │  → "半导体产业链"
          │  生成英文副标题   │  → "SEMICONDUCTOR INDUSTRY CHAIN"
          └────────┬─────────┘
                   │
          ┌────────▼─────────┐
 STEP 2   │  AI 产业链解构    │  Claude 扮演产业分析师
          │  生成 JSON 数据   │  上中下游 → 子环节 → 代表企业
          │  500+ 家企业      │  遵循 prompt-template.md 规范
          └────────┬─────────┘
                   │
          ┌────────▼─────────┐
 STEP 3   │  HTML 渲染        │  纯 HTML/CSS/JS，无外部依赖
          │  visual-spec.md  │  1400px 固定宽度，渐变配色
          │  写入 Desktop    │  品牌水印 + 流向指示器
          └────────┬─────────┘
                   │
          ┌────────▼─────────┐
 STEP 4   │  Playwright 截图  │  3x deviceScaleFactor
          │  高清 PNG 输出    │  fullPage: true
          │  ~2-3MB          │  保存到 Desktop
          └────────┬─────────┘
                   │  (feishu 分支继续)
          ┌────────▼─────────┐
 STEP 5   │  飞书多维表格     │  自动创建 Bitable App
          │  数据展平写入     │  每家公司一条记录
          │  返回表格链接     │  支持筛选/分组/导出
          └──────────────────┘
```

### 文件结构

```
industry-chain-chart/
├── SKILL.md                    # 主工作流定义
│                               #   main 分支: STEP 1-4（纯图谱）
│                               #   feishu 分支: STEP 1-5（图谱 + 飞书多维表格）
├── references/
│   ├── prompt-template.md      # AI 产业分析师角色 + 7 步生成规范
│   ├── visual-spec.md          # 完整 HTML/CSS 模板 + 设计规范
│   └── feishu-bitable-spec.md  # 飞书多维表格 API 规范（仅 feishu 分支）
├── assets/
│   └── demo-ai-industry-chain.png  # 示例图片
├── LICENSE
└── README.md
```

---

## Design System

图谱采用精心设计的视觉系统，适合直接用于专业报告：

| 设计要素 | 规范 |
|---------|------|
| **页面宽度** | 1400px 固定宽度 |
| **背景** | #f8f7f4 米白色 |
| **上游配色** | 靛蓝渐变 #3730a3 → #4f46e5 |
| **中游配色** | 青色渐变 #115e59 → #0d9488 |
| **下游配色** | 琥珀渐变 #92400e → #d97706 |
| **标题** | 40px / 800 weight + 英文副标题 |
| **卡片** | 12px 圆角 + 双层阴影 |
| **公司标签** | 按环节配色 + · 分隔 |
| **流向指示** | ▼ 符号连接上中下游 |
| **截图分辨率** | 3x（约 4500px 宽） |

---

## Customization

### 修改配色

编辑 `references/visual-spec.md` 中的 CSS 变量：

```css
/* 上游 */
.section-upstream .main-section-header { background: linear-gradient(135deg, #3730a3, #4f46e5); }

/* 中游 */
.section-midstream .main-section-header { background: linear-gradient(135deg, #115e59, #0d9488); }

/* 下游 */
.section-downstream .main-section-header { background: linear-gradient(135deg, #92400e, #d97706); }
```

### 修改水印

在 `references/visual-spec.md` 的 HTML 模板中搜索 `top-logo` 和 `footer`，替换为你的品牌信息。

### 调整企业数量

编辑 `references/prompt-template.md` 中的"三步筛选法"，修改每个子-子环节的企业数量要求。

---

## Want More? Try the Full Web App

> **这个 Skill 是 CLI 版的快速生成器。如果你需要更强大的功能，试试完整版 Web 应用。**

<p align="center">
  <a href="https://chain.hiic.ai">
    <img src="https://img.shields.io/badge/🌐_Try_Full_Web_App-chain.hiic.ai-4f46e5?style=for-the-badge&labelColor=1e293b" alt="Try Web App" />
  </a>
</p>

### CLI Skill vs Web App

| 功能 | CLI Skill (本项目) | [Web App](https://chain.hiic.ai) |
|------|:-:|:-:|
| 一键生成产业链图谱 | ✅ | ✅ |
| 高清 PNG 导出 | ✅ | ✅ |
| 交互式图谱浏览 | - | ✅ |
| 节点点击查看详情 | - | ✅ |
| AI 产业洞察分析 | - | ✅ |
| 实时数据更新 | - | ✅ |
| 团队协作共享 | - | ✅ |
| 自定义编辑图谱 | - | ✅ |
| 多种导出格式 | PNG | PNG / SVG / PDF |
| 历史图谱管理 | - | ✅ |
| API 接口 | - | ✅ |

**适用场景推荐：**

- **用 CLI Skill**：快速生成一张图谱用于报告/PPT、个人研究、一次性使用
- **用 Web App**：团队协作、持续跟踪产业动态、需要交互式探索、批量生成

---

## Use Cases

- **投资研究**：快速梳理目标行业的上下游格局，识别关键供应商和竞争对手
- **招商引资**：为政府/园区生成专业的产业链招商地图
- **行业报告**：为咨询报告和分析文档提供高质量的产业链可视化
- **供应链管理**：可视化供应链全貌，识别潜在风险节点
- **竞品分析**：定位目标公司在产业链中的位置，发现上下游机会
- **教学科研**：产业经济学、供应链管理等课程的教学辅助工具

---

## Contributing

欢迎贡献！以下是几个方向：

- **新增产业模板**：提供特定行业的预设 JSON 数据
- **优化提示词**：改进 `prompt-template.md` 中的分析师角色定义
- **视觉改进**：优化 `visual-spec.md` 中的 HTML/CSS 设计
- **多语言支持**：添加英文、日文等语言的产业链生成能力

### 提交 PR

```bash
# Fork 本项目
git clone https://github.com/YOUR_USERNAME/industry-chain-chart.git
cd industry-chain-chart

# 创建分支
git checkout -b feature/your-feature

# 提交修改
git add .
git commit -m "feat: your feature description"
git push origin feature/your-feature

# 创建 Pull Request
```

---

## FAQ

<details>
<summary><b>Q: 需要 API Key 吗？</b></summary>

不需要额外的 API Key。本 Skill 直接利用 Claude Code 的能力生成数据，不调用任何外部 API。你只需要有 Claude Code CLI 的访问权限。
</details>

<details>
<summary><b>Q: 生成一张图谱需要多久？</b></summary>

取决于 Claude 的响应速度和产业链的复杂度。通常包含 JSON 生成、HTML 渲染和截图三个步骤。
</details>

<details>
<summary><b>Q: 可以自定义企业列表吗？</b></summary>

可以。生成后的 HTML 文件可以直接编辑。修改 `DATA` 对象中的 `代表公司` 数组，然后在浏览器中刷新即可看到更新。
</details>

<details>
<summary><b>Q: 支持英文输出吗？</b></summary>

当前版本主要面向中文产业链分析。英文支持在 roadmap 中，欢迎贡献 PR。
</details>

<details>
<summary><b>Q: Playwright 安装失败怎么办？</b></summary>

运行 `npx playwright install chromium`。如果仍然失败，Skill 会自动回退，提供 HTML 文件路径让你在浏览器中打开。
</details>

---

## Star History

如果这个项目对你有帮助，请给个 Star ⭐

---

## License

[MIT](./LICENSE) &copy; [lius](https://github.com/liusai0820)

---

<p align="center">
  <sub>Built with Claude Code &bull; Powered by Claude Opus</sub><br/>
  <sub>Full Web App: <a href="https://chain.hiic.ai"><b>chain.hiic.ai</b></a></sub>
</p>
