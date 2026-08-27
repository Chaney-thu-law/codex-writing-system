# Codex Writing System —— 个人学术写作风格系统

这是一个配合 Codex / Claude Code 等编码代理使用的**个人写作风格沉淀系统**。它的目标不是一次性生成文本，而是长期积累三样东西：

1. **风格画像**（style_profile.md）——你如何提出问题、界定概念、推进论证、控制结论边界
2. **负面清单**（negative_rules.md）——你讨厌的 AI 腔、论证毛病和"不像你"的特征
3. **修订痕迹**（revision_pairs + edit_deltas.md）——从你每次亲改 AI 稿件的差异中持续学习

本仓库内置了一个**中文法学学术写作**的完整示例画像（基于四篇论文语料提炼），你可以直接参考它的颗粒度，替换为你自己领域的语料。

## 快速开始（三步）

### 第一步：放入你的语料

把 3—5 篇能代表你本人风格的 docx/pdf 放进：

```
references/corpus/core/
```

要求：优先选择你亲自大改的终稿、单作者作品、代表作。合著作品也可以，但最好在 `corpus_index.md` 里注明。

> 注意：`.gitignore` 已默认排除所有语料文件，你的论文不会被提交到仓库。

### 第二步：建立风格画像

对你的 agent 说（或在 Codex 中直接使用 `build-style-profile` skill）：

```
请读取 references/corpus/core/ 中的语料，使用 build-style-profile 建立
references/style_profile.md 初版，并补全 references/corpus_index.md。
重点提炼我的问题提出方式、概念界定方式、段落推进方式、结论边界控制方式。
完成后向我总结 8—12 条最稳定特征。
```

### 第三步：开始使用

起草、润色、从修改中学习，均有现成模板，见 `PROMPT_TEMPLATES.md`。最常用的三句：

- **起草**：`请根据 references/style_profile.md，使用 draft-in-my-voice 起草【主题】的正文段落`
- **润色**：`请使用 draft-in-my-voice 润色我下面这段文字，先给最小改动版，再给优化版`
- **学习**：粘贴【系统原稿】+【我改后】两段，说 `使用 learn-from-edits 粘贴模式分析这组对照`

## 核心机制：越用越像你

```
语料 ──build-style-profile──▶ style_profile.md（长期画像）
                                    ▲
                                    │ 累计≥2次才升级
                                    │
你亲改 AI 稿件 ──learn-from-edits──▶ edit_deltas.md（证据缓冲区）
        │                                │
        └── 删除类发现 ──────────▶ negative_rules.md（负面清单）
```

关键设计：**同类修改出现 2 次才写入长期画像**，首次只记"待验证"，避免把一次性偏好误判为永久规则；**删除比新增权重更高**，因为它更能反映你的厌恶点。

## 目录结构

```
├── AGENTS.md                  # 写作宪章：agent 处理写作任务的最高规则
├── 00_START_HERE.md           # 快速入口：按使用场景导航
├── TASK_MENU.md               # 任务菜单：8 类任务 × 输入 × 输出 × 提示词
├── PROMPT_TEMPLATES.md        # 可直接复制的提示词模板
├── .agents/skills/            # 三个 skill
│   ├── build-style-profile/   #   从语料提炼风格画像
│   ├── draft-in-my-voice/     #   按画像起草/润色
│   └── learn-from-edits/      #   从修改对照中学习
└── references/
    ├── corpus/core/           # 你的语料（gitignore，不入库）
    ├── extracted/             # docx 提取的纯文本（gitignore）
    ├── revision_pairs/        # 旧稿-改后稿对照样本（gitignore）
    ├── style_profile.md       # 风格画像【示例：法学写作者】
    ├── negative_rules.md      # 负面清单【示例】
    ├── task_preferences.md    # 分文体偏好【示例】
    ├── corpus_index.md        # 语料台账
    └── edit_deltas.md         # 修订偏好记录
```

`references/` 下的示例文件来自一位法学研究者的真实画像，展示了这套系统应有的颗粒度：每条规则带来源语料编号和信心等级（高/中高/中），可直接执行而非空泛评论。使用时整体替换为你自己的内容即可。

## 与 obsidian-codex-legal-research-agent 的配合

本系统可作为独立风格后端，被 [obsidian-codex-legal-research-agent](https://github.com/Chaney-thu-law/obsidian-codex-legal-research-agent)（Obsidian 法学研究写作代理）通过 `style_system_path` 配置调用，为其论文起草提供风格约束。两个仓库可独立使用。

## 使用边界

- 系统不替代你的判断：画像标注了"信心不足"的区域，材料不足时 agent 会明说而非硬写
- 风格画像的质量取决于语料质量：亲自大改的终稿 > 代表作 > 普通投稿稿
- 建议每积累 5—10 组修改对照后，让 agent 复核一次画像的一致性

## 使用教程（分步骤）

### 第 1 步：初始化画像（一次性）

把 3—5 篇代表作放入 `references/corpus/core/`，然后对 agent 说：

```
请读取 references/corpus/core/ 中的语料，使用 build-style-profile 建立
references/style_profile.md 初版，并补全 references/corpus_index.md。
完成后向我总结 8—12 条最稳定特征。
```

### 第 2 步：日常起草与润色

- 起草：`请根据 references/style_profile.md，使用 draft-in-my-voice 起草【主题】的正文段落`
- 润色：粘贴你的段落，`请使用 draft-in-my-voice 润色，先给最小改动版，再给优化版`

### 第 3 步：从你的修改中学习（持续）

每次你亲改了 AI 生成的文字，粘贴【系统原稿】+【我改后】两段，说：

```
使用 learn-from-edits 粘贴模式分析这组对照
```

系统会归档样本并更新 `edit_deltas.md`；同类修改出现 2 次才写入长期画像。

### 第 4 步：维护

- 新增论文语料后：`请使用 build-style-profile 增量更新画像，不要轻易推翻旧规则`
- 每 5—10 组修改对照后：`请复核 style_profile 的一致性，列出相互矛盾的规则`

## 常见问题

**Q：合著论文可以当语料吗？**
可以。默认信任你对该文代表性的说明，不因合著形式自动降权；在 `corpus_index.md` 里备注即可。

**Q：语料会被上传到 GitHub 吗？**
不会。`.gitignore` 已排除 `references/corpus/` 下所有 docx/pdf 和 `extracted/`、`revision_pairs/` 的样本内容，仓库只含方法与示例画像。

**Q：画像会不会越学越偏？**
机制上做了防护：同类修改出现 2 次才升级为长期规则；与既有画像冲突的发现先记为"待验证冲突"而非直接推翻。定期让 agent 复核一致性即可。

**Q：示例画像是我的还是原作者的？**
仓库自带的是一位中文法学写作者的真实画像示例，展示系统应有的颗粒度。使用时用自己的语料重新生成并整体替换 `references/` 下的示例文件。

**Q：没有 Codex，能用 Claude Code / 其他代理吗？**
可以。系统本体是 Markdown 规则 + 三个 SKILL.md（标准 skill 格式），任何支持读取项目文件的编码代理都能使用；不依赖特定客户端。

## 许可

MIT License，见 [LICENSE](LICENSE)。示例画像文件（style_profile / negative_rules / task_preferences）仅供参考，不代表任何第三方观点。
