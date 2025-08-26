# 🎬 Movie Semantic Search – Assignment  

**Author**: Swasti Srivastava (221020452, DSAI)  

This project implements a **semantic search engine for movie plots**. Using `SentenceTransformers` with the `all-MiniLM-L6-v2` model, the system encodes movie descriptions into embeddings and retrieves the most relevant titles based on cosine similarity.  

---

## 🔍 Features
- Semantic search logic implemented in **`movie_search.py`**  
- Encodes movie plots into embeddings with `all-MiniLM-L6-v2`  
- Ranks movies using **cosine similarity (scaled between 0–1)**  
- Provides a **command-line interface (CLI)** for easy querying  
- Includes a **demo dataset (`movies.csv`)** with movie `title` and `plot`  
- Contains **unit tests (`tests/test_movie_search.py`)** to verify correctness  

---

## 📂 Project Structure
```

movie-search-assignment/
│── movie\_search.py          # Core semantic search implementation
│── movies.csv               # Sample dataset
│── tests/
│   └── test\_movie\_search.py # Unit tests
│── requirements.txt         # Project dependencies
└── README.md                # Documentation

````

---

## ⚙️ Requirements
- Python **3.9+**  
- Git  

---

## 🚀 Setup Instructions (Windows)

### 1. Clone the Repository
```powershell
git clone https://github.com/your-username/movie-search-assignment.git
cd movie-search-assignment
````

### 2. Create and Activate Virtual Environment

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```powershell
pip install -r requirements.txt
```

---

## ▶️ Running the Search

Run a query from the terminal:

```powershell
python movie_search.py --query "spy thriller in Paris" --top-n 3
```

This will print a table showing the **movie titles** and their **similarity scores**.

---

## 🧪 Running Tests

To check if everything is working properly:

```powershell
python -m unittest tests/test_movie_search.py -v
```

---

## 📌 Notes

* Model used: `sentence-transformers/all-MiniLM-L6-v2`
* Similarity metric: **cosine similarity (0 to 1)**
* On the first run, the model will be downloaded automatically (requires internet)

---

## 💡 Example Usage

```powershell
python movie_search.py --query "spy thriller in Paris" --top-n 2
```

👉 Expected output: *Spy Movie* (or similar) should rank first.

---

## 🛠️ Troubleshooting

* If the model doesn’t download, make sure your internet is working.
* If the virtual environment fails to activate, try running with the environment’s Python directly:

```powershell
.\venv\Scripts\python.exe movie_search.py --query "spy thriller in Paris" --top-n 3
```

---

✅ That’s it! You now have a working **semantic search tool for movies**.

```

Would you like me to also prepare a **minimal academic submission version** (shorter, straight to the point) for when you submit this assignment formally?
```
