[English](./README.md) | [中文说明](./README_zh.md)

# Blog to Obsidian (OpenCode 技能)

这是一个为 [OpenCode](https://github.com/chengazhen/oh-my-opencode) 设计的强大技能 (Skill)。它可以自动抓取外文博客文章、生成摘要、进行段落级的中英对照翻译，并自动注入大量的 Obsidian 双向链接，最后将其作为标准 Markdown 文件直接保存到你的 Obsidian 库中。

## ✨ 核心特性

- **自动化网页抓取**：精准提取文章正文，自动忽略侧边栏、导航和评论区。
- **AI 智能总结**：生成中文的核心主旨 (Executive Summary)、客观评价、核心论点与逻辑，以及金句摘录。
- **中英对照阅读**：逐段翻译文章（英文原文 -> 简体中文），非常适合学习和深度阅读。
- **卡片盒 (Zettelkasten) 就绪**：在中文翻译中极其激进地注入 Obsidian 内部链接 (`[[...]]`)，涵盖专有名词、人名和抽象概念，为未来的知识碰撞最大化创造可能。
- **标准化格式**：采用极简且美观的 Markdown 模板，并包含专门为 Obsidian 优化的 YAML frontmatter（头部属性）。

## 🚀 安装与配置指南

1. 将 `blog-to-obsidian` 文件夹复制到你的 OpenCode skills 目录中（通常位于 `~/.config/opencode/skills/`）。
2. **⚠️ 重要：必须配置保存路径**
   打开本目录下的 `SKILL.md` 文件，配置你个人的 Obsidian 库路径。
   
   找到 **Step 4: Format and Save** 下面的这一行：
   ```markdown
   - **Directory**: `<YOUR_OBSIDIAN_VAULT_ABSOLUTE_PATH>/Inbox`
   ```
   将 `<YOUR_OBSIDIAN_VAULT_ABSOLUTE_PATH>/Inbox` 替换为你希望保存文章的**绝对路径**。
   
   *Windows 示例：* `D:/Obsidian/MyVault/10-Inbox`
   *macOS 示例：* `/Users/username/Documents/Obsidian/MyVault/Inbox`
   
   *（注意：请务必使用正斜杠 `/` 作为路径分隔符）*

3. **(可选) 自定义默认标签**：
   在 `SKILL.md` 的 Output Template (输出模板) 部分，你可以将默认的 `Input/Blog` 标签修改为你自己 PKM 系统中常用的标签（例如：`Inbox/Web`、`ReadItLater` 等）。

## 💡 如何使用

在你的 OpenCode 聊天界面中，直接丢给 AI 一个网址并触发该技能：

> "帮我把这篇博客翻译到 obsidian 里：https://example.com/some-great-article"

或者使用斜杠命令（如果已配置）：

> "/blog-to-obsidian https://example.com/some-great-article"

剩下的工作 AI 会自动完成——静默抓取、翻译、分析，并将完美的 Markdown 文件保存到你的库中！

## ⚠️ 隐私警告

如果你 fork 或修改了此技能，请**绝对不要**提交任何包含你 API 密钥的 `.env` 文件。请妥善保护你的凭证安全。