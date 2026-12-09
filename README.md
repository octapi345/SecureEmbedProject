# SecureEmbedProject
Extension of Embed Genius tool to generate more secure code

Prerequisites: Arduino CLI, USB driver (CH340/CP2102), LLM API key

See prompts.txt for the Prompts used in testing the application

# Running
```bash
git clone https://github.com/octapi345/SecureEmbedProject.git
cd SecureEmbedProject

# Frontend
npm install

# Backend
pip install -r backend/requirements.txt

# Dev mode (Electron + Python backend)
npm run dev

# Build
npm run build:win    # Windows
npm run build:mac    # macOS
```

1. Go to **Settings** — configure LLM API key, Arduino CLI path, serial port, and board type
2. Go to **Task Config** — select components, map pin connections, describe your task in natural language
3. Toggle Secure Mode switch to turn on security feature
4. Click **Start Pipeline** 
