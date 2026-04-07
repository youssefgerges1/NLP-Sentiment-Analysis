# Sentiment Analysis API

A RESTful API for training and deploying text classification/sentiment analysis models using FastAPI and scikit-learn.

## Features

- **Train custom models** - Train text classification models with your own labeled data
- **Single & batch predictions** - Predict sentiment for one or multiple texts
- **Async training** - Non-blocking model training in background threads
- **Model persistence** - Trained models are saved and automatically loaded on startup
- **API Key authentication** - Secure endpoints with X-API-Key header
- **Docker support** - Easy containerized deployment

## Tech Stack

- **FastAPI** - Modern, fast web framework
- **scikit-learn** - ML library (TF-IDF + Logistic Regression pipeline)
- **Uvicorn** - ASGI server
- **Pydantic** - Data validation
- **Docker** - Containerization

## Installation

### Local Setup

1. Clone the repository and navigate to the project directory

2. Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/Mac
   venv\Scripts\activate     # Windows
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Create a `.env` file based on `.env.example`:
   ```env
   APP_NAME="Sentiment-Analysis"
   VERSION="1.0"
   API_SECRET_KEY=your_secret_key_here
   ```

5. Run the server:
   ```bash
   uvicorn main:app --reload --port 8080
   ```

### Docker Setup

1. Build the image:
   ```bash
   docker build -t sentiment-analysis-api .
   ```

2. Run the container:
   ```bash
   docker run -p 8080:8080 --env-file .env sentiment-analysis-api
   ```

## API Endpoints

All endpoints require the `X-API-Key` header for authentication.

### Health Check
```
GET /
```
Returns app name and version.

### Status
```
GET /status
```
Returns current model status, trained classes, and evaluation metrics.

### Train Model
```
POST /train
```
**Request Body:**
```json
{
  "texts": ["I love this!", "This is terrible", "Great product"],
  "labels": ["positive", "negative", "positive"]
}
```

### Single Prediction
```
POST /predict
```
**Request Body:**
```json
{
  "text": "This is amazing!"
}
```
**Response:**
```json
{
  "text": "This is amazing!",
  "predictions": {
    "positive": 0.85,
    "negative": 0.15
  }
}
```

### Batch Prediction
```
POST /predict-batch
```
**Request Body:**
```json
{
  "texts": ["I love it", "Not good at all"]
}
```

## Project Structure

```
├── main.py                 # FastAPI application entry point
├── requirements.txt        # Python dependencies
├── Dockerfile             # Docker configuration
├── .env                   # Environment variables
└── src/
    ├── controllers/
    │   └── NLPTrainer.py  # ML model training & prediction logic
    ├── models/
    │   ├── request.py     # Pydantic request models
    │   └── response.py    # Pydantic response models
    ├── helpers/
    │   └── config.py      # Configuration & environment variables
    └── assets/
        └── storage/       # Saved models & status files
```

## API Documentation

Once the server is running, access the interactive API documentation at:
- **Swagger UI**: `http://localhost:8080/docs`
- **ReDoc**: `http://localhost:8080/redoc`

## License

MIT License
