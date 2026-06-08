# Seedance Skill 项目

基于 Claude Code Skill 系统的 Seedance 2.0（即梦）视频提示词生成器项目。

## 项目结构

```
.
├── .claude/
│   └── skills/
│       └── seedance/
│           └── SKILL.md           # Seedance 视频提示词 Skill 定义
├── .gitignore
└── README.md
```

## 包含的 Skill

### Seedance 视频提示词生成器

为字节跳动即梦平台的 **Seedance 2.0** 视频生成模型编写高质量的中文提示词。

**触发方式：**
- 使用 `/seedance` 命令
- 提到：Seedance、即梦、视频提示词、视频生成、AI视频、短剧、广告视频、视频延长

**核心能力：**
- 纯文本生成、一致性控制、运镜复刻、特效复刻
- 剧情创作、视频延长、声音控制、一镜到底
- 视频编辑、音乐卡点

详见 [.claude/skills/seedance/SKILL.md](.claude/skills/seedance/SKILL.md)

## 安装与使用

1. 克隆本仓库
2. 在项目目录启动 Claude Code：`claude`
3. 输入 `/seedance` 或描述视频创意即可自动激活

## 来源

基于 [seedance-prompt-skill](https://github.com/songguoxs/seedance-prompt-skill) 部署。
