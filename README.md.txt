# Nova AI Chatbot (Flask + Vanilla JS, No API Key Required)

A clean, responsive AI chatbot web application built with **Python Flask** and **HTML/CSS/JavaScript**. It uses free public [Pollinations.ai](https://pollinations.ai/) endpoints for text chat, vision (image Q&A), and image generation—no API keys or paid accounts required.

## Project Structure

```text
nova-ai-chatbot/
├── app.py
├── requirements.txt
├── templates/
│   └── index.html
└── static/
    ├── style.css
    └── script.js
```

> **Important:** If you downloaded individual files, place `index.html` inside a `templates/` folder and `style.css` + `script.js` inside a `static/` folder. If you use `ai_chatbot_flask.zip`, this folder structure is already set up.

## Local Setup & Run

1. **Create and activate a virtual environment** (recommended):
   ```bash
   python -m venv venv
   # Windows:
   venv\Scripts\activate
   # macOS / Linux:
   source venv/bin/activate
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Flask server**:
   ```bash
   python app.py
   ```

4. **Open in your browser**:
   Visit `http://127.0.0.1:5000`

## Features Included

- **No API Key Needed**: Uses `https://text.pollinations.ai/openai` for text/vision and `https://image.pollinations.ai/prompt/...` for image generation.
- **Image Generation Mode**: Toggle **Generate Image** in the composer, choose an aspect ratio (`1:1`, `16:9`, `9:16`), and view generated images inline.
- **Image Upload (Vision)**: Click the paperclip icon (`📎`) to upload a PNG/JPG/WEBP/GIF image (up to 10 MB) and ask questions about it.
- **Themes & Responsive UI**: Dark Mode, Light Mode, mobile slide-out drawer, and persistent chat history via `localStorage`.
- **Pro Upgrade Modal (Mock)**: Click **Upgrade to Pro** to preview unlocking unlimited image credits, 1024px HD output, and the exclusive **Midnight Aurora** theme. Replace the `activateProBtn` click handler in `static/script.js` with a Stripe or Razorpay checkout flow for production billing.
