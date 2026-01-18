# 🎬 Movie Recommendation System

A modern, full-stack movie recommendation system built with **FastAPI** and **Streamlit**, leveraging **TF-IDF** content-based filtering and **TMDB API** for rich movie metadata and genre-based recommendations.

![Python Version](https://img.shields.io/badge/python-3.11.9-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.111.0-009688.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-1.36.0-FF4B4B.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

## ✨ Features

- 🔍 **Smart Search**: Keyword-based movie search with autocomplete suggestions
- 🎯 **Dual Recommendation Engine**:
  - **TF-IDF Content-Based Filtering**: Analyzes movie descriptions and metadata for similar content
  - **Genre-Based Recommendations**: Discovers popular movies in the same genre using TMDB
- 🎨 **Modern UI**: Clean, responsive Streamlit interface with poster grids and detailed movie cards
- 🏠 **Home Feed**: Browse trending, popular, top-rated, now playing, and upcoming movies
- 📊 **Rich Movie Details**: Posters, backdrops, overviews, genres, and release dates
- ⚡ **Fast API Backend**: RESTful API with CORS support for easy integration
- 🎭 **TMDB Integration**: Real-time data from The Movie Database API

## 🏗️ Architecture

```
┌─────────────────┐
│   Streamlit UI  │  (app.py)
│   Frontend      │
└────────┬────────┘
         │ HTTP Requests
         ▼
┌─────────────────┐
│   FastAPI       │  (main.py)
│   Backend       │
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌────────┐ ┌──────────┐
│ TF-IDF │ │ TMDB API │
│ Engine │ │          │
└────────┘ └──────────┘
```

## 🚀 Quick Start

### Prerequisites

- Python 3.11.9
- TMDB API Key ([Get one here](https://www.themoviedb.org/settings/api))

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/Movie_Recommendation_System.git
   cd Movie_Recommendation_System
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**
   
   Create a `.env` file in the project root:
   ```env
   TMDB_API_KEY=your_tmdb_api_key_here
   ```

### Running the Application

#### Option 1: Run Both Services Separately

1. **Start the FastAPI backend**
   ```bash
   uvicorn main:app --reload --port 8000
   ```

2. **Start the Streamlit frontend** (in a new terminal)
   ```bash
   streamlit run app.py
   ```

3. **Access the application**
   - Streamlit UI: http://localhost:8501
   - FastAPI Docs: http://localhost:8000/docs

#### Option 2: Production Deployment

The backend is deployed on Render. Update the `API_BASE` in `app.py` to point to your deployed backend URL.

## 📁 Project Structure

```
Movie_Recommendation_System/
│
├── app.py                  # Streamlit frontend application
├── main.py                 # FastAPI backend server
├── movies.ipynb            # Data preprocessing notebook
│
├── df.pkl                  # Processed movie dataframe
├── indices.pkl             # Title-to-index mapping
├── tfidf.pkl               # TF-IDF vectorizer object
├── tfidf_matrix.pkl        # TF-IDF similarity matrix
├── movies_metadata.csv     # Raw movie dataset
│
├── requirements.txt        # Python dependencies
├── runtime.txt             # Python version for deployment
├── .env                    # Environment variables (not tracked)
├── .gitignore              # Git ignore rules
└── README.md               # Project documentation
```

## 🔧 API Endpoints

### Core Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/health` | Health check |
| `GET` | `/home` | Get home feed (trending, popular, etc.) |
| `GET` | `/tmdb/search` | Search movies by keyword |
| `GET` | `/movie/id/{tmdb_id}` | Get movie details by TMDB ID |
| `GET` | `/movie/search` | Bundle: details + TF-IDF + genre recommendations |
| `GET` | `/recommend/tfidf` | TF-IDF recommendations only |
| `GET` | `/recommend/genre` | Genre-based recommendations |

### Example API Usage

```python
import requests

# Search for movies
response = requests.get("http://localhost:8000/tmdb/search", params={"query": "avengers"})
movies = response.json()

# Get recommendations
response = requests.get("http://localhost:8000/movie/search", params={
    "query": "The Dark Knight",
    "tfidf_top_n": 12,
    "genre_limit": 12
})
recommendations = response.json()
```

## 🎯 How It Works

### 1. **TF-IDF Content-Based Filtering**
   - Analyzes movie overviews, genres, and metadata
   - Creates a TF-IDF matrix representing movie features
   - Computes cosine similarity to find similar movies
   - Pre-computed and stored in `tfidf_matrix.pkl` for fast lookups

### 2. **Genre-Based Recommendations**
   - Extracts genres from the selected movie
   - Queries TMDB's discover API for popular movies in the same genre
   - Filters out the original movie from results

### 3. **Hybrid Approach**
   - Combines both methods for comprehensive recommendations
   - TF-IDF for content similarity
   - Genre-based for popular alternatives

## 🛠️ Technologies Used

### Backend
- **FastAPI**: Modern, fast web framework for building APIs
- **Uvicorn**: ASGI server for FastAPI
- **Pandas & NumPy**: Data manipulation and numerical operations
- **Scikit-learn**: TF-IDF vectorization and similarity computation
- **SciPy**: Sparse matrix operations
- **HTTPX**: Async HTTP client for TMDB API calls
- **Python-dotenv**: Environment variable management

### Frontend
- **Streamlit**: Interactive web application framework
- **Requests**: HTTP library for API communication

### Data Source
- **TMDB API**: The Movie Database for real-time movie data

## 📊 Dataset

The system uses the **Movies Metadata** dataset, which includes:
- Movie titles, overviews, and descriptions
- Release dates and runtime
- Genres and production companies
- Vote averages and popularity scores

The dataset is preprocessed in `movies.ipynb` and stored as pickle files for efficient loading.

> **⚠️ Important Note**: The data files (`*.pkl` and `*.csv`) are not included in this repository due to their large size (>80MB total). You'll need to:
> 1. Download the [Movies Metadata dataset](https://www.kaggle.com/datasets/rounakbanik/the-movies-dataset)
> 2. Run the `movies.ipynb` notebook to generate the required pickle files
> 3. Or use your own movie dataset and adapt the preprocessing pipeline

## 🎨 UI Features

- **Responsive Grid Layout**: Adjustable columns (4-8) for poster display
- **Smart Search**: Real-time autocomplete with dropdown suggestions
- **Movie Details Page**: 
  - High-quality posters and backdrops
  - Comprehensive movie information
  - Dual recommendation sections
- **Home Feed Categories**:
  - Trending (daily)
  - Popular
  - Top Rated
  - Now Playing
  - Upcoming

## 🔒 Environment Variables

Create a `.env` file with the following:

```env
TMDB_API_KEY=your_api_key_here
```

> **Note**: Never commit your `.env` file to version control. It's already included in `.gitignore`.

## 📝 Development

### Data Preprocessing

The `movies.ipynb` notebook contains the data preprocessing pipeline:
1. Load raw movie metadata CSV
2. Clean and transform data
3. Generate TF-IDF matrix
4. Create title-to-index mappings
5. Export pickle files for production use

### Adding New Features

1. **Backend**: Add new endpoints in `main.py`
2. **Frontend**: Update UI components in `app.py`
3. **Data**: Modify preprocessing in `movies.ipynb`

## 🚢 Deployment

### Backend (Render/Heroku)
1. Push code to GitHub
2. Connect repository to Render/Heroku
3. Set environment variable `TMDB_API_KEY`
4. Deploy with `runtime.txt` specifying Python 3.11.9

### Frontend (Streamlit Cloud)
1. Push code to GitHub
2. Connect to Streamlit Cloud
3. Update `API_BASE` in `app.py` to production backend URL
4. Deploy

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- [The Movie Database (TMDB)](https://www.themoviedb.org/) for providing the API
- [Streamlit](https://streamlit.io/) for the amazing frontend framework
- [FastAPI](https://fastapi.tiangolo.com/) for the high-performance backend framework

## 📧 Contact

Your Name - [@yourtwitter](https://twitter.com/yourtwitter)

Project Link: [https://github.com/yourusername/Movie_Recommendation_System](https://github.com/yourusername/Movie_Recommendation_System)

---

⭐ **If you found this project helpful, please give it a star!** ⭐
