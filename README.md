# Skills

个人 AI Agent Skills 仓库。集中维护可跨项目、跨客户端复用的工作规范。

## Skill 目录

| Skill | 用途 | 链接 |
| --- | --- | --- |
| adaptive-ui | 自适应界面设计、前端实现与视觉验收 | [查看规范](skills/adaptive-ui/SKILL.md) · [Raw](https://raw.githubusercontent.com/exfeitu/skills/main/skills/adaptive-ui/SKILL.md) |
| timeline-ui | 连续缩放时间轴、热力密度带与短条气泡展开规范 | [查看规范](skills/timeline-ui/SKILL.md) · [Raw](https://raw.githubusercontent.com/exfeitu/skills/main/skills/timeline-ui/SKILL.md) |

## 使用方式

将对应 Skill 的 Raw 链接附在任务中，并要求 AI 完整读取和遵循。支持 Agent Skills 的客户端也可安装对应的独立技能目录。

例如：

> 请完整读取 https://raw.githubusercontent.com/exfeitu/skills/main/skills/adaptive-ui/SKILL.md ，并遵循其中的设计与验收规范。

Codex 本地安装示例（在 Bash 中执行）：

```bash
git clone https://github.com/exfeitu/skills.git
mkdir -p ~/.agents/skills
cp -R skills/skills/adaptive-ui ~/.agents/skills/
```

随后调用 $adaptive-ui。其他客户端按其支持的方式安装。

## 目录约定

```text
skills/
  README.md
  AGENTS.md
  skills/
    <skill-name>/
      SKILL.md
      agents/        # 可选：客户端元数据
      references/    # 可选：补充规范
      scripts/       # 可选：可执行辅助工具
      assets/        # 可选：模板与素材
```

每个 Skill 独立维护，目录名使用小写 kebab-case。SKILL.md 是主入口，后续版本保持链接稳定；版本历史由 Git 管理。只创建实际需要的辅助目录。
