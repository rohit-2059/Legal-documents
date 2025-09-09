# Legal Task Portal

A Flask web application that helps users find and get information about legal and government tasks.

## Features
- Browse legal tasks and their requirements
- Find nearest offline centers using location services
- Natural language search powered by Google Gemini AI
- Responsive web interface

## Environment Variables Required
- `GEMINI_API_KEY`: Your Google Gemini API key

## Deployment
This application is configured for deployment on Render with the following files:
- `Procfile`: Defines the web process
- `requirements.txt`: Python dependencies
- `runtime.txt`: Python version specification

## Local Development
1. Install dependencies: `pip install -r requirements.txt`
2. Set up environment variables in `.env` file
3. Run: `python app.py`
