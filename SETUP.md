# ChatWell - AI Mental Health Assistant

## Setup Instructions

### Prerequisites
- PHP 8.1+
- MySQL 8.0+
- Composer
- Web browser with camera/microphone support

### Installation Steps

1. **Navigate to the project directory**
   ```bash
   cd chatwell
   ```

2. **Install dependencies**
   ```bash
   composer install
   ```

3. **Configure database**
   
   Edit `.env` file and update the DATABASE_URL:
   ```env
   DATABASE_URL="mysql://root:your_password@127.0.0.1:3306/chatwell?serverVersion=8.0.32&charset=utf8mb4"
   ```

4. **Create database**
   ```bash
   php bin/console doctrine:database:create
   php bin/console doctrine:schema:create
   ```

5. **Create a user**
   ```bash
   php bin/console app:create-user your_email@domain.com your_password
   ```

6. **Start the development server**
   ```bash
   php -S localhost:8000 -t public
   ```

7. **Access the application**
   
   Open your browser and navigate to: `http://localhost:8000/login`
   
   Login with the credentials you created in step 5.

### API Keys Configuration

Edit the `.env` file and add your API keys:

```env
OPENROUTER_API_KEY=your_openrouter_api_key
DEEPGRAM_API_KEY=your_deepgram_api_key
OPENAI_TTS_API_KEY=your_openai_tts_api_key
```

Get your free API keys from:
- **OpenRouter**: https://openrouter.ai
- **Deepgram**: https://deepgram.com
- **OpenAI**: https://platform.openai.com

### Features

1. **Camera & Microphone**: Click the camera/mic buttons to enable video and audio
2. **Voice Input**: Click the record button to speak to the AI coach
3. **Text Chat**: Type messages in the input field
4. **Emotion Analysis**: View detected mood and stress scores
5. **Text-to-Speech**: AI responses are automatically spoken aloud
6. **Crisis Detection**: AI will respond with crisis resources if concerning keywords are detected

### Architecture

- **Backend**: Symfony 6 with Doctrine ORM
- **Frontend**: Twig templates + Vanilla JavaScript
- **Database**: MySQL with entities for UserSession, Conversation, Message, EmotionAnalysis
- **AI**: OpenRouter (LLM), Deepgram (STT), OpenAI (TTS)

### Security Features

- Authentication required (form login)
- CSRF protection on all forms
- Rate limiting (10 requests per minute per user)
- Input validation
- Emotion analysis for user safety

### Project Structure

```
chatwell/
├── src/
│   ├── Controller/
│   │   ├── AiAssistantController.php
│   │   └── SecurityController.php
│   ├── Entity/
│   │   ├── User.php
│   │   ├── UserSession.php
│   │   ├── Conversation.php
│   │   ├── Message.php
│   │   └── EmotionAnalysis.php
│   ├── Service/
│   │   ├── OpenRouterService.php
│   │   ├── DeepgramService.php
│   │   ├── OpenAITtsService.php
│   │   ├── EmotionAnalysisService.php
│   │   └── RateLimiterService.php
│   └── Command/
│       └── CreateUserCommand.php
├── templates/
│   ├── base.html.twig
│   ├── ai_assistant/
│   │   └── index.html.twig
│   └── security/
│       └── login.html.twig
├── public/
│   ├── js/
│   │   └── ai-assistant.js
│   └── css/
│       └── ai-assistant.css
└── config/
    └── packages/
        ├── security.yaml
        └── doctrine.yaml
```
