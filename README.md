# Movie Recommender System 🎬

A machine learning-based web application that recommends movies similar to a user's choice. This project uses content-based filtering to suggest the best matches based on movie metadata.

## 🚀 Features
* **Search Functionality:** Select a movie from a database of thousands.
* **Similarity Engine:** Uses Cosine Similarity to find the closest matches.
* **Interactive UI:** Built with Streamlit for a seamless user experience.

## 🛠️ Tech Stack
* **Language:** Python
* **Machine Learning:** Scikit-learn, Pandas, NumPy
* **Frontend:** Streamlit
* **Data Storage:** Pickle (for pre-computed similarity matrices)

## 📁 Project Structure
* `app.py`: The main entry point for the web application.
* `movies.pkl`: Serialized movie data and similarity matrix.
* `requirements.txt`: List of dependencies required to run the project.
* `.gitignore`: Files to be excluded from the repository.

## ⚙️ Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/akku-0908/movie_recommender.git](https://github.com/akku-0908/movie_recommender.git)
   cd movie_recommender
