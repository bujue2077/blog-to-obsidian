[English](./README.md) | [中文说明](./README_zh.md)

# Blog to Obsidian (OpenCode Skill)

A powerful skill for [OpenCode](https://github.com/chengazhen/oh-my-opencode) that automatically scrapes foreign blog articles, summarizes them, translates them paragraph by paragraph, and saves them directly into your Obsidian vault with profuse bidirectional links.

## ✨ Features

- **Automated Web Scraping**: Extracts only the main article content, ignoring sidebars and comments.
- **AI Summarization**: Generates an executive summary, an objective opinion, key arguments, and golden sentence highlights in Chinese.
- **Bilingual Reading Experience**: Translates the article paragraph by paragraph (Original English -> Simplified Chinese).
- **Zettelkasten Ready**: Aggressively injects Obsidian internal links (`[[...]]`) into the translated text for named entities and abstract concepts, maximizing future creative connections.
- **Standardized Formatting**: Saves everything in a clean Markdown template with a YAML frontmatter tailored for Obsidian.

## 🚀 Installation & Setup

1. Copy the `blog-to-obsidian` folder into your OpenCode skills directory (typically `~/.config/opencode/skills/`).
2. **IMPORTANT: Configuration Required**
   Open the `SKILL.md` file in this folder and configure your personal Obsidian vault path.
   
   Find this line under **Step 4: Format and Save**:
   ```markdown
   - **Directory**: `<YOUR_OBSIDIAN_VAULT_ABSOLUTE_PATH>/Inbox`
   ```
   Change `<YOUR_OBSIDIAN_VAULT_ABSOLUTE_PATH>/Inbox` to the absolute path where you want the articles saved.
   
   *Example for Windows:* `D:/Obsidian/MyVault/10-Inbox`
   *Example for macOS:* `/Users/username/Documents/Obsidian/MyVault/Inbox`
   
   *(Note: Always use forward slashes `/` for paths)*

3. **(Optional) Customize Default Tags**:
   In the `SKILL.md` output template section, you can change the default `Input/Blog` tag to whatever fits your PKM taxonomy (e.g., `Inbox/Web`, `ReadItLater`).

## 💡 How to Use

In your OpenCode interface, simply trigger the skill by asking the AI to process a URL:

> "Help me translate this blog to obsidian: https://example.com/some-great-article"

or use the slash command if configured:

> "/blog-to-obsidian https://example.com/some-great-article"

The AI will handle the rest—scraping, translating, analyzing, and saving the markdown file silently into your vault!

## ⚠️ Privacy Warning

Do **NOT** commit any `.env` files containing your API keys if you fork or modify this skill. Always keep your credentials secure.