# Reels Video Maker ⭐

An automated n8n workflow that generates and uploads YouTube Shorts videos automatically. This workflow streamlines the entire process of creating short-form video content - from topic generation to YouTube upload.

![n8n](https://img.shields.io/badge/n8n-Workflow-orange)
![YouTube](https://img.shields.io/badge/YouTube-Shorts-red)
![AI](https://img.shields.io/badge/AI-Powered-blue)

## ✨ Features

- **AI Topic Generation**: Automatically generates engaging YouTube Shorts topics using Google Gemini
- **Google Sheets Integration**: Manages video tasks and tracks status in Google Sheets
- **Automated Scene Generation**: Creates 6-scene video scripts with voiceover text and image prompts
- **Video Rendering**: Renders videos using JSON2Video API with customizable templates
- **Auto Upload**: Automatically uploads completed videos to YouTube
- **Status Tracking**: Monitors video rendering progress and updates sheets accordingly

## 🚀 How It Works

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Topic      │────▶│   Scenes     │────▶│   Submit     │
│   Generator  │     │   Generator  │     │   Job        │
└──────────────┘     └──────────────┘     └──────────────┘
                                                  │
                                                  ▼
                     ┌──────────────┐     ┌──────────────┐
                     │   YouTube    │◀────│   Wait &     │
                     │   Upload     │     │   Check      │
                     └──────────────┘     └──────────────┘
```

### Workflow Steps:

1. **Topic Generation**: Uses AI to generate 5 engaging mystery/horror topics
2. **Sheets Integration**: Adds topics to Google Sheets with configuration (voice, language, image model)
3. **Description & Tags**: Generates YouTube SEO description and tags
4. **Scene Generation**: Creates 6-scene scripts with voiceover and image prompts
5. **Video Rendering**: Submits job to JSON2Video API
6. **Status Check**: Monitors rendering progress (waits 15 seconds)
7. **Download & Upload**: Downloads completed video and uploads to YouTube
8. **Update Status**: Updates Google Sheets with video URL

## 📋 Prerequisites

- **n8n**: Self-hosted or cloud n8n instance
- **Google Gemini API**: For AI topic and scene generation
- **Google Sheets**: For task management (with OAuth2)
- **JSON2Video API**: For video rendering
- **YouTube API**: For video uploads

## 🔧 Setup Instructions

### 1. Clone or Import Workflow

Import the `Reels Video Maker.json` file into your n8n instance.

### 2. Configure Credentials

Create the following credentials in n8n:

| Credential | Service | Setup |
|------------|---------|-------|
| `Header Auth account` | JSON2Video API | Get API key from json2video.com |
| `Google Sheets account` | Google Sheets | OAuth2 authentication |
| `Google Gemini(PaLM) API` | Google Gemini | Get API key from Google AI Studio |
| `YouTube account` | YouTube | OAuth2 authentication |
| `OpenRouter account` | OpenRouter | Get API key from openrouter.ai |

### 3. Configure Google Sheets

1. Create a Google Sheet with these columns:
   - Id, Topic, Language, Voice Name, Voice Model, Image Model, Subtitles Model, Subtitles Font, Status, Result
2. Share the sheet with your n8n Google Sheets service account
3. Update the document ID in workflow nodes

### 4. Update Template ID

In the "Submit a short Job" node, update the `template` value with your JSON2Video template ID.

## 📊 Supported Configuration

| Setting | Options |
|---------|---------|
| Voice Model | azure |
| Image Model | flux-schnell |
| Subtitles Model | default |
| Subtitles Font | Oswald Bold |

## 🎬 Example Output

This workflow creates mystery/horror themed YouTube Shorts with:
- 6 scene video structure
- AI-generated voiceover scripts
- Photo-realistic image prompts
- Auto-generated descriptions and SEO tags

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📝 License

This project is licensed under the MIT License.

## 🙏 Acknowledgments

- [n8n](https://n8n.io/) - Workflow automation platform
- [JSON2Video](https://json2video.com/) - Video rendering API
- [Google Gemini](https://deepmind.google/technologies/gemini) - AI language model

## 📞 Support

If you encounter any issues or have questions:
1. Check the n8n workflow execution logs
2. Verify all credentials are properly configured
3. Ensure API quotas are not exceeded

---

**⭐ Don't forget to star this repository if it helped you!**
