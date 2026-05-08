# Gemini Chat - AI Assistant

A modern, ChatGPT-style web chatbot powered by Google Gemini API. Built with vanilla JavaScript in a single HTML file with no build tools or external dependencies.

## Installation

### Step 1: Get Gemini API Key

1. Open [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Click "Create API Key"
3. Copy your API key (free tier available)

### Step 2: Download or Clone

Clone this repository:
```bash
git clone https://github.com/yourusername/nova-ai-chat.git
cd nova-ai-chat
```

Or download the `index.html` file directly.

### Step 3: Run the App

No installation required. Simply open `index.html` in your browser:

**Option A - Direct File:**
- Double-click `index.html` or drag it into your browser

**Option B - Local Server (Recommended):**

Using Python:
```bash
python -m http.server 8000
# Visit http://localhost:8000
```

Using Node.js (with http-server):
```bash
npx http-server
# Visit http://localhost:8080
```

Using PHP:
```bash
php -S localhost:8000
# Visit http://localhost:8000
```

### Step 4: Configure

1. Paste your API key in the input field at the bottom
2. Or open Settings (gear icon) to configure model and temperature
3. Start chatting

## Configuration

| Setting | Default | Notes |
|---------|---------|-------|
| API Key | Required | Get from Google AI Studio |
| Model | Gemini 2.0 Flash | Switch models in Settings |
| Temperature | 0.7 | Range: 0.0 (precise) to 2.0 (creative) |
| Theme | Light | Toggle dark/light mode |


## Browser Support

- Chrome 51+
- Firefox 54+
- Safari 10+
- Edge 79+

## Security

- API keys stored only in browser localStorage
- All HTML rendered with DOMPurify sanitization
- No external API calls except to Gemini
- No server, no data collection


## Technologies

- Vanilla JavaScript (ES6+)
- HTML5 / CSS3
- Marked.js (markdown parsing)
- Highlight.js (code syntax highlighting)
- DOMPurify (HTML sanitization)
- Google Gemini API


## Support

For issues or questions, open an issue on GitHub or visit [Google AI Studio](https://makersuite.google.com/)