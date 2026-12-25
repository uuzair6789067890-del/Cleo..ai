# ✨ Cleo.ai — Your Personal AI Desktop Assistant

**Cleo.ai** is a smart AI-powered desktop assistant for Windows 10 and Windows 11. It supports voice commands, text chat, computer automation, AI-powered tasks, image generation, and much more.

## 🚀 Features

- AI-powered conversations
- Voice assistant with wake-word support
- English, Urdu, and Roman Urdu support
- Open applications using voice commands
- Search and open websites
- Create documents and manage files
- AI image generation
- AI voice generation
- AI video creation
- Chat history and memory
- Smart reminders and notes
- Emergency STOP button
- Permission and privacy controls
- Black and red user interface

## 🔑 API Setup

Cleo.ai uses OpenAI-compatible APIs to connect with AI models.

You need an API key to enable intelligent AI conversations and advanced AI tasks.

### Supported AI Providers

**1. Groq (Recommended)**
- Free API key option.
- Fast AI responses.
- Website: https://console.groq.com/keys

**2. Google Gemini**
- Free API key option.
- Supports image understanding with compatible models.
- Website: https://aistudio.google.com/apikey

**3. OpenRouter**
- Provides access to different AI models.
- Some models have free usage.
- Website: https://openrouter.ai/keys

### How to Add Your API Key

1. Open Cleo.ai.
2. Go to Settings.
3. Open AI Model settings.
4. Select your preferred AI provider.
5. Click Get Free Key.
6. Create an API key on the provider's website.
7. Copy your API key.
8. Paste it into Cleo.ai.
9. Click Save Key.
10. Click Test Connection.

**Important API Information:**
- API keys are not included with Cleo.ai.
- You must create your own API key.
- Free API plans have usage limits.
- Some providers offer paid models and services.
- Never share your API key publicly.
- Cleo.ai stores the API key in Windows Credential Manager.

## 💻 Installation Guide

### Method 1: Run Cleo.ai from Source

1. Download and install Python 3.12.
2. Select "Add Python to PATH" during installation.
3. Extract the Cleo.ai ZIP file.
4. Open the extracted folder.
5. Double-click `setup_and_run.bat`.
6. Wait for the required packages to install.
7. Cleo.ai will launch automatically.

### Method 2: Build Windows EXE

1. Install Python 3.12.
2. Extract the project folder.
3. Double-click `build_exe.bat`.
4. Wait for the build process.
5. Open the `dist` folder.
6. Find `CleoAI.exe`.
7. Double-click to launch.

The EXE can run without installing Python separately.

## 🎤 How to Use Voice Assistant

1. Launch Cleo.ai.
2. Press START LISTENING.
3. Say "Cleo" or "Cleo AI".
4. Cleo will respond with "Yes Boss!"
5. Give your voice command.

You can also type messages directly in the chat box.

## 🗣️ Example Commands

| Command | Action |
|---|---|
| Open Chrome | Opens Chrome |
| Open Notepad | Opens Notepad |
| Open YouTube | Opens YouTube |
| Search Python tutorials | Searches the web |
| What time is it? | Tells the current time |
| Take a note | Saves a note |
| Remind me in 10 minutes | Creates a reminder |
| Stop listening | Stops microphone listening |

## 🎨 Creative Studio

Cleo.ai includes a creative studio with:

- AI Image Generation
- AI Voice Generation
- AI Video Generation
- Image-to-Video
- AI Scene Creation
- Image Upscaling
- Creative Prompt Improvement

Some creative features use free online services and require an internet connection.

## 🔒 Security and Privacy

Cleo.ai includes permission controls to protect your computer.

- API keys are stored in Windows Credential Manager.
- Sensitive file operations require approval.
- File operations are restricted to approved folders.
- Deletion uses a recoverable trash folder.
- An emergency STOP button is available.
- Microphone listening starts only after pressing START LISTENING.

**Privacy Notice:** AI prompts and speech transcription may be sent to external online services. Review the privacy policies of those services before using them.

## ⚙️ System Requirements

- Operating System: Windows 10 / Windows 11
- Python: 3.12 (for source installation)
- Internet connection
- Microphone (for voice features)
- Speakers or headphones

## 🛠️ Troubleshooting

**AI is not responding:**
- Check your internet connection.
- Verify your API key.
- Test your connection in Settings → AI.

**Voice is not working:**
- Check microphone permissions.
- Select the correct microphone.
- Check Windows sound settings.

**API Error 429:**
- You may have reached the free usage limit.
- Wait and try again or select another provider.

**Application is not starting:**
- Install Python 3.12.
- Run `setup_and_run.bat` again.
- Check the application log at `%APPDATA%\CleoAI\cleo.log`.

## 📂 Project Structure

- `main.py` — Main application launcher
- `beast/` — AI engine and application modules
- `assets/` — Icons and images
- `tests/` — Automated tests
- `requirements.txt` — Required Python packages
- `setup_and_run.bat` — Installation and launch
- `build_exe.bat` — Windows EXE builder

## ❤️ Credits

Developed as an independent AI desktop assistant project.

**Cleo.ai — Your Desktop. Your Assistant. Your AI.**

---

*Version: 1.0*

*Platform: Windows 10 / Windows 11*

*License: See repository license information.*
