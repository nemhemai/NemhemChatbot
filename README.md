# Nemhem Chatbot Setup Guide
A comprehensive AI chatbot application featuring multiple specialized models for different use cases including medical analysis, coding assistance, mathematics, and multimodal interactions.

## Features
- **Multi-Model AI Support**: Integrated with specialized Ollama models for different domains
- **Web Search Integration**: Local SearXNG instance for enhanced search capabilities
- **Full-Stack Architecture**: React frontend with FastAPI backend
- **Medical AI**: Specialized medical consultation with Med-Alpaca model
- **Code Assistant**: Advanced coding support with Qwen2.5-Coder
- **Mathematics Solver**: Dedicated math problem solving with Qwen2-Math
- **Multimodal Support**: Text and image processing with Qwen2.5VL

## Prerequisites
Install the following software on your system:
- Docker Desktop
- Python 3.8+
- Node.js 16+
- Git
- Ollama

## Project Structure
```
nemhemchatbot/
├── nemhem/
    └── nemhem/
        └── nemhemmain/
            ├── backend/        # Backend API services
            └── frontend/       # Frontend React application
```

## Installation Steps

### 1. Download Required Ollama Models
```bash
ollama pull qwen2.5vl:latest
ollama pull qwen2.5-coder:latest  
ollama pull qwen2-math:7b
ollama pull alibayram/med-alpaca-2-7b-chat
```

**Models Overview:**
- `qwen2.5vl:latest` → Multilingual Model (Text & Images)
- `qwen2.5-coder:latest` → Coding Assistant
- `qwen2-math:7b` → Mathematics Model
- `alibayram/med-alpaca-2-7b-chat` → Medical Model

### 2. Setup SearXNG with Docker
Go to your Desktop and create a new folder named `searxng`:
```
Desktop/
└── searxng/
```

Inside the `searxng` folder, create two files:

`docker-compose.yml`
```yaml
version: '3.8'
services:
  searxng:
    image: searxng/searxng:latest
    container_name: searxng
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - ./config:/etc/searxng:rw
    environment:
      - SEARXNG_BASE_URL=http://localhost:8080/
      - UWSGI_WORKERS=4
      - UWSGI_THREADS=4
    cap_drop:
      - ALL
    cap_add:
      - CHOWN
      - SETGID
      - SETUID
```

`settings.yml`
```yaml
version: '3.8'

services:
  searxng:
    image: searxng/searxng:latest
    container_name: searxng
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - ./config:/etc/searxng:rw
    environment:
      - SEARXNG_BASE_URL=http://localhost:8080
      - UWSGI_WORKERS=4
      - UWSGI_THREADS=4
    cap_drop:
      - ALL
    cap_add:
      - CHOWN
      - SETGID
      - SETUID
```

Start SearXNG from the `searxng` folder:
```bash
docker-compose up -d
```

### 3. Clone Project
```bash
git clone <repository-url>
cd nemhemchatbot/nemhem/nemhem/nemhemmain
```

### 4. Backend Setup
```bash
cd backend
python -m venv venv
venv\Scripts\activate  # On Windows
# source venv/bin/activate  # On Linux/Mac
pip install -r requirements.txt
python main.py
```

➡️ **Backend runs on:** http://localhost:8000

### 5. Frontend Setup
Open a new terminal:
```bash
cd nemhemchatbot/nemhem/nemhem/nemhemmain/frontend
npm install
npm run dev
```

➡️ **Frontend runs on:** http://localhost:3000

## Running the Application

### Start All Services

**Start SearXNG**
```bash
docker start searxng
```

**Start Backend**
```bash
cd backend
venv\Scripts\activate
python main.py
```

**Start Frontend**
```bash
npm run dev
```

**Verify Ollama**
```bash
ollama serve
```

## Access Points
- **Frontend** → http://localhost:3000
- **Backend API** → http://localhost:8000
- **SearXNG** → http://localhost:8080

## Usage
1. Access the frontend application at http://localhost:3000
2. Select your desired AI model based on your needs:
   - Medical questions → Med-Alpaca model
   - Coding assistance → Qwen2.5-Coder
   - Math problems → Qwen2-Math
   - General chat with images → Qwen2.5VL
3. The application will automatically route your queries to the appropriate specialized model

## Troubleshooting

### Common Issues
- **Ollama models not responding**: Ensure `ollama serve` is running
- **SearXNG not accessible**: Verify Docker container is running with `docker ps`
- **Backend connection errors**: Check if all required Python packages are installed
- **Frontend build errors**: Ensure Node.js version is 16+ and dependencies are installed

### Port Conflicts
If you encounter port conflicts, modify the port numbers in:
- `docker-compose.yml` for SearXNG
- Backend configuration for API server
- Frontend configuration for development server

## Development
This project supports hot-reloading for both frontend and backend development. Make your changes and the application will automatically refresh.

## Contributing
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License
[Add your license information here]

---
*Note: This setup provides a complete offline AI chatbot solution with web search capabilities. All models run locally for privacy and performance.*