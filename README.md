# Global News Hub

A full-stack news application that allows users to browse news from different countries with advanced filtering capabilities.

## Features

- **Country Selection**: Choose from dropdown or card view
- **Advanced Filtering**: Category, language, sources, date range, keywords
- **Database Storage**: All fetched news stored in MongoDB
- **Responsive Design**: Works on desktop and mobile
- **Real-time Data**: Fetches latest news from NewsAPI

## Tech Stack

- **Frontend**: React, Vite, TailwindCSS, DaisyUI
- **Backend**: Node.js, Express, MongoDB
- **API**: NewsAPI.org

## Setup Instructions

### Backend Setup
1. Navigate to backend directory: `cd backend`
2. Install dependencies: `npm install`
3. Start server: `npm run dev`
4. Server runs on http://localhost:5000

### Frontend Setup
1. Navigate to frontend directory: `cd frontend`
2. Install dependencies: `npm install`
3. Start development server: `npm run dev`
4. App runs on http://localhost:5173

## API Endpoints

- `GET /api/news` - Fetch news with filters
- `GET /api/sources` - Get available news sources
- `GET /api/news/stored` - Get stored news from database
- `GET /api/health` - Health check

## Environment Variables

The NewsAPI key is currently hardcoded. For production, use environment variables.

## Database

MongoDB is used to store all fetched news articles with metadata and filter information.