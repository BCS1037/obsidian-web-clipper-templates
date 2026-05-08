# Obsidian Web Clipper Templates

A collection of highly optimized templates for the [Obsidian Web Clipper](https://obsidian.md/clipper) extension. These templates are designed to provide a seamless capturing experience for ChatGPT, WeChat Articles, and YouTube Videos, ensuring rich metadata and clean formatting in your vault.

## 🚀 Templates Included

### 1. ChatGPT Clipper
Designed to capture AI conversations with clear distinction between participants.
- **Features**: Automatically identifies User and ChatGPT messages using CSS selectors and adds headers for readability.
- **Triggers**: Works on all `chatgpt.com` share and conversation links.
- **Storage**: Default path `Clippings/`.

### 2. WeChat Clipper
Optimized for WeChat Official Account articles (`mp.weixin.qq.com`).
- **Features**: 
    - Extracts publication date, author, and cover image.
    - **Smart Tagging**: Automatically generates 3-5 relevant tags in Chinese using AI.
    - **Smart Summary**: Generates a concise one-sentence core summary.
- **Storage**: Default path `@Inbox/Clippings`.

### 3. YouTube Clipper
Captures video metadata and transcripts for your digital garden.
- **Features**: 
    - Embeds the video thumbnail.
    - Automatically pulls the video transcript (if available).
    - Descriptive note naming: `Author – Video Title`.
- **Storage**: Default path `@Inbox/Clippings`.

## 📦 How to Use

1. **Install the Extension**: Ensure you have the [Obsidian Web Clipper](https://obsidian.md/clipper) extension installed in your browser.
2. **Open Settings**: Click the extension icon and go to **Settings** -> **Templates**.
3. **Import Template**:
    - Click **Import**.
    - Choose the `.json` file from the `templates/` folder in this repository.
    - Alternatively, copy the JSON content and paste it into the import field.
4. **Configure**: Adjust the `path` and `properties` to match your personal Obsidian vault structure if necessary.

## 🛠 Customization

Each template is a JSON file that follows the Obsidian Clipper schema. Feel free to fork this repository and modify the:
- `noteContentFormat`: To change how the body of the note looks.
- `properties`: To add/remove YAML frontmatter fields.
- `triggers`: To add more websites where the template should activate.

## 🤝 Contributing

If you have a template for another platform (e.g., Medium, Twitter, GitHub) that you'd like to share, feel free to open a Pull Request!

## 📄 License

MIT License. Feel free to use, modify, and share.
