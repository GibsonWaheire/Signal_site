# Signal Site - Full Stack Application

A modern full-stack application with React frontend and Flask backend for generating AI-powered trading signals.

## Project Structure

```
Signal_site/
├── client/          # React/Vite/TailwindCSS frontend
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── services/
│   └── package.json
│
└── backend/         # Flask API
    ├── routes/
    ├── services/
    └── app.py
```

## Setup Instructions

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Create virtual environment:
```bash
python3 -m venv venv
```

3. Activate virtual environment:
```bash
# On macOS/Linux:
source venv/bin/activate

# On Windows:
venv\Scripts\activate
```

4. Install dependencies:
```bash
pip install -r requirements.txt
```

5. (Optional) Set OpenAI API key:
```bash
export OPENAI_API_KEY=your_api_key_here
```

6. Run the Flask server:
```bash
python app.py
```

The backend will run on `http://localhost:5000`

### Frontend Setup

1. Navigate to client directory:
```bash
cd client
```

2. Install dependencies:
```bash
npm install
```

3. Run the development server:
```bash
npm run dev
```

The frontend will run on `http://localhost:5173` (or another port if 5173 is taken)

## Usage

1. Start the backend server first (Flask on port 5000)
2. Start the frontend server (Vite dev server)
3. Open your browser to the frontend URL
4. Click "Generate Signal" to get an AI-generated trading signal

## Features

- Clean, modern UI with TailwindCSS
- React frontend with Vite
- Flask backend with CORS enabled
- AI endpoint with OpenAI integration (falls back to mock responses if no API key)
- Proper separation of concerns (routes, services, components)

# Signal_site
