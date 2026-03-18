# Finance Context 开源金融知识与AI工作流百科

## 👏 欢迎访问 Finance Context [https://financecontext.com/](https://financecontext.com/)

> [!NOTE]
> 本项目正在持续开发中，欢迎大家参与贡献。

我们致力于金融知识的**开源**与**汉化**，将华尔街投行、PE、买方研究的核心工作流以 Finance 101 教育形式呈现，并结合 AI 插件生态，帮助从业者和学习者掌握金融分析的核心技能。

We are committed to the open-sourcing and localization of financial services knowledge, presenting core Wall Street workflows (investment banking, private equity, equity research, wealth management) as Finance 101 educational guides, combined with AI plugin tooling to help practitioners and learners master financial analysis.

本项目由 [LLMQuant](https://llmquant.com/) 社区支持，是 [Quant Wiki](https://quant-wiki.com/) 的姊妹项目。

## **Content**

Finance Context 涵盖金融服务行业五大核心领域 + 合作伙伴插件，提供中英双语 230+ 页 Finance 101 教育内容：

| 模块 | 命令数 | 技能数 | 内容概要 |
|------|:---:|:---:|------|
| **金融分析 Financial Analysis** | 8 | 10 | DCF（折现现金流）、Comps（可比公司分析）、LBO（杠杆收购）、三表模型、竞争分析 |
| **股票研究 Equity Research** | 9 | 9 | 财报分析、启动覆盖、投资论点追踪、晨报、催化剂日历 |
| **投资银行 Investment Banking** | 7 | 9 | CIM（保密信息备忘录）、并购模型、买方名单、路演材料 |
| **私募股权 Private Equity** | 10 | 10 | 交易筛选、尽职调查、IC备忘录、回报分析、价值创造计划 |
| **财富管理 Wealth Management** | 6 | 6 | 客户审阅、财务规划、投资组合再平衡、税损收割 |
| **LSEG 合作伙伴** | 8 | 8 | 债券相对价值、外汇套利、互换曲线、期权波动率、宏观利率 |
| **S&P Global 合作伙伴** | — | 3 | 公司简报（Tear Sheet）、融资摘要、业绩预览 |

**每一页都包含：**
- 🎓 **"什么是[概念]？"** — Finance 101 从零讲起
- 💼 **"为什么重要"** — 真实职场场景，谁在用、怎么用
- 📖 **"核心概念"** — 关键术语表（中英对照）
- ⚙️ **"工作流程"** — 分步教学，解释每一步的 Why
- 🔧 **"如何添加到本地环境"** — 插件安装、数据源配置、代码示例
- ✅ **"最佳实践"** — 来自实战的经验总结

## Contributing

我们非常欢迎大家为 Finance Context 贡献内容！

### 如何贡献

1. **Fork 本仓库** 并克隆到本地
2. **选择你想贡献的内容**：
   - 📝 改进现有页面的教育内容（修正错误、增加示例、补充细节）
   - 🌐 改进中文翻译质量（确保专业术语准确、表达自然）
   - 📚 添加新的金融概念讲解
   - 🔧 添加新的工作流或技能
   - 🐛 修复网站显示问题
3. **创建分支并提交 PR**

### 内容规范

**英文页面（`docs/en/`）：**
- 每个技能页面必须包含：What is it? / Why It Matters / Key Concepts / How It Works / How to Add to Your Local Context / Best Practices
- 使用 Mintlify MDX 组件：`<Note>`, `<Warning>`, `<Tip>`, `<Steps>`, `<CardGroup>`, `<Card>`, `<Accordion>`

**中文页面（`docs/zh/`）：**
- 写原创中文教育内容，不要直接翻译英文版
- 金融术语必须附带英文：例如 DCF（折现现金流）、IRR（内部收益率）、WACC（加权平均资本成本）
- 可以加入中国市场特有的例子（A股、Wind/Choice 数据源、人民币计价）

**文件格式：**
```yaml
---
title: "页面标题"
description: "一行描述"
---
```

### 目录结构

```
docs/
├── mint.json              # Mintlify 配置文件
├── logo/                  # Logo 文件
├── en/                    # 英文内容
│   ├── introduction.mdx
│   ├── getting-started.mdx
│   ├── financial-analysis/
│   │   ├── overview.mdx
│   │   ├── commands/      # 命令页面（简短）
│   │   └── skills/        # 技能页面（详细教育内容）
│   ├── equity-research/
│   ├── investment-banking/
│   ├── private-equity/
│   ├── wealth-management/
│   └── partner-built/
│       ├── lseg/
│       └── spglobal/
└── zh/                    # 中文内容（镜像英文结构）
    ├── introduction.mdx
    └── ...
```

## Local Deploy

首先拉取代码，然后进入项目目录。

```bash
git clone https://github.com/LLMQuant/finance-context.git
cd finance-context
```

安装 Mintlify CLI（需要 Node.js >= 20）：

```bash
npm install -g mintlify
```

本地预览：

```bash
cd docs
mintlify dev
```

浏览器打开 `http://localhost:3000` 即可预览。

## LICENSE

**署名-非商业性使用-相同方式共享 4.0 国际 (CC BY-NC-SA 4.0)**

考虑到金融知识的独特性和保护贡献者的权益，我们使用的[许可协议](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.zh-Hans)概要 (但不是替代) 。 [免责声明](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh#).

**您可以自由地：**

- **共享** — 在任何媒介以任何形式复制、发行本作品
- **演绎** — 修改、转换或以本作品为基础进行创作

只要你遵守许可协议条款，许可人就无法收回你的这些权利。

**惟须遵守下列条件：**

- **署名** — 您必须给出[适当的署名](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh#)，提供指向本许可协议的链接，同时[标明是否（对原始作品）作了修改](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh#)。您可以用任何合理的方式来署名，但是不得以任何方式暗示许可人为您或您的使用背书。
- **非商业性使用** — 您不得将本作品用于[商业目的](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh#)。
- **相同方式共享** — 如果您再混合、转换或者基于本作品进行创作，您必须基于[与原先许可协议相同的许可协议](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh#) 分发您贡献的作品。
- **没有附加限制** — 您不得适用法律术语或者 [技术措施](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh#) 从而限制其他人做许可协议允许的事情。

### 声明：

- 您不必因为公共领域的作品要素而遵守许可协议，或者您的使用被可适用的 [例外或限制](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh#)所允许。
- 不提供担保。许可协议可能不会给与您意图使用的所必须的所有许可。例如，其他权利比如[形象权、隐私权或人格权](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh#)可能限制您如何使用作品。

## A Special Thanks

Finance Context 的建立深受 [Anthropic Financial Services Plugins](https://github.com/anthropics/financial-services-plugins) 的启发。原始插件提供了优秀的金融工作流技能和命令定义，我们在此基础上将其转化为 Finance 101 教育内容，并提供中英双语版本，使金融知识更加开放、易懂、可用。

Finance Context 是 [LLMQuant](https://llmquant.com/) 社区的项目之一，与 [Quant Wiki](https://quant-wiki.com/) 共同致力于量化金融与 AI 知识的开源与普及。

在此，我们向 Anthropic 团队、原始插件贡献者以及 LLMQuant 社区的所有成员表示衷心的感谢！

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=LLMQuant/finance-context&type=Date)](https://star-history.com/#LLMQuant/finance-context&Date)
