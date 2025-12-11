# Chatbox Qing - 中文汉字笔画教学聊天机器人

这是一个专为中文汉字笔画顺序（笔顺）教学设计的聊天机器人，可以集成到 Articulate Storyline 360 中。

## 功能特点

- 🤖 AI 驱动的中文笔画教学助手
- 📱 响应式设计，适配各种屏幕尺寸
- 💬 实时流式响应，提供流畅的对话体验
- 🎨 美观的 UI 设计，带有龙形图标
- 📝 对话历史记录（本地存储）

## 技术栈

- HTML5
- CSS3
- JavaScript (原生)
- Google Gemini API

## 部署说明

### Vercel 部署

1. 将代码推送到 GitHub 仓库
2. 在 Vercel 上导入 GitHub 仓库
3. 部署完成后，将 Vercel 提供的 URL 添加到 Storyline 360 的 Web Object 中

### Storyline 360 集成

1. 在 Storyline 360 中插入 Web Object
2. 输入 Vercel 部署的 URL
3. 设置 Web Object 属性：
   - 允许交互
   - 调整大小以适应内容

## 文件结构

```
├── index.html      # 主 HTML 文件
├── script.js       # JavaScript 逻辑
├── style.css       # 样式文件
├── dragon.png      # 聊天机器人图标
├── vercel.json     # Vercel 配置文件
└── README.md       # 项目说明
```

## 注意事项

⚠️ **重要**: 当前 API 密钥直接写在代码中。在生产环境中，建议使用环境变量来保护 API 密钥。

## 许可证

MIT License

