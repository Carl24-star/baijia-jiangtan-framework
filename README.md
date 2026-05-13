# 百家讲坛 · 学术大众化方法论

> 「让一亿人'不准确地'了解，比让一百万人'准确地'了解，哪个更有价值？」

基于 CCTV-10 标杆节目《百家讲坛》20+ 年历史、30+ 位核心主讲人、70+ 个经典系列的深度调研，提炼出的一套**学术大众化知识传播操作系统**。

## 这是什么

一个 Claude Code / Codex / Cursor 可用的 **Agent Skill**。当你需要：

- 分析知识传播策略
- 设计大众化叙事方案
- 评估学术→大众语言的质量
- 把复杂知识讲得通俗易懂
- 理解"为什么百家讲坛成功了而我的讲座没人听"

这个 Skill 会以结构化框架帮你思考和执行。

## 核心内容

| 模块 | 内容 |
|------|------|
| **7 个心智模型** | 连续剧式传播、人物驱动叙事、三层过滤、悬念驱动、五类叙事人格、争议即传播、双引擎 |
| **10 条决策启发式** | "我奶奶能听懂吗"、先结论后过程、45分钟只讲一件事…… |
| **表达 DNA** | 电视学者语体特征表 + 经典语言模板 |
| **7 种风格分类** | 故事悬念型、学术严谨型、情感共鸣型、评书演义型、考据推论型、文化博物型、诗意人文型 |
| **完整时间线** | 2001-2026 六个阶段的演化与 60+ 关键事件 |

## 安装

### Claude Code

```bash
npx skills add swu586115-blip/baijia-jiangtan-framework
```

或手动安装：

```bash
git clone https://github.com/swu586115-blip/baijia-jiangtan-framework.git
# 将目录放入 .claude/skills/ 并确保 Claude Code 能读取
```

### 其他 Agent 平台

本 Skill 兼容任何支持 Markdown 格式 Skill 定义的 Agent 平台（Codex, Cursor, Cline, Amp 等）。将 `SKILL.md` 放入对应平台的 skills 目录即可。

## 触发词

在对话中使用以下关键词即可激活：
- `百家讲坛` / `学术大众化` / `知识传播`
- `故事化叙事` / `把XX讲给大众`
- `怎么讲得通俗易懂` / `学术转大众`
- `电视讲座` / `通俗化表达`

## 目录结构

```
├── SKILL.md                          # 主文件：心智模型+启发式+表达DNA
├── README.md                         # 本文件
├── scripts/                          # 工具脚本
└── references/
    └── research/
        ├── 01-program-system.md      # 节目历史、结构、选题体系
        ├── 02-key-lecturers.md       # 7种风格×15位核心主讲人
        ├── 03-narrative-framework.md # 叙事框架与故事化方法论
        ├── 04-expression-dna.md      # 12位主讲人语言DNA速查
        ├── 05-impact-criticism.md    # 社会影响+学术争议+衰落分析
        └── 06-timeline.md           # 2001-2026完整时间线
```

## 调研方法论

本 Skill 由 [女娲 · Skill造人术](https://github.com/alchaincyf/nuwa-skill) 驱动生成。

- **调研时间**：2026年5月
- **主要来源**：维基百科（中英文条目）、CCTV官网、公开媒体报道、视频内容分析
- **信息源黑名单**：知乎、微信公众号、百度百科
- **一手来源占比**：约 40%

## 诚实边界

- 本 Skill 是**知识传播方法论**，不是知识本身
- 方法论偏向人文社科（历史/文学/哲学），对自然科学知识传播需调整
- 制作流程细节和具体收视率数据未充分验证
- 2024-2026年最新动态以推断为主

## 许可

MIT

## 作者

- 创建者：[花叔](https://x.com/AlchainHust) · 女娲 Skill造人术
- GitHub：[swu586115-blip](https://github.com/swu586115-blip)
