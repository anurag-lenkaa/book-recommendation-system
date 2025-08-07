
# 📚 Book Recommendation System

A full-stack project that recommends books based on popularity, content similarity, and collaborative filtering. Includes exploratory data analysis (EDA), model building, and optional deployment.

---

## 🔍 Project Overview

This system aims to increase book sales and user engagement by recommending relevant books to users. It analyzes user ratings, book metadata, and similarities across titles using multiple recommendation techniques.

---

## 💡 Features

- 📊 **EDA** on book sales, genres, ratings, and authors
- ⭐ **Popularity-Based Recommender**
- 📚 **Content-Based Filtering** using TF-IDF + Cosine Similarity
- 👥 **Collaborative Filtering** using Surprise (KNN/Matrix Factorization)
- 🧾 Clean and reusable notebook format
- 🌐 Deployable using Flask or Streamlit

---

## 🛠 Tech Stack

- **Languages:** Python  
- **Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Surprise  
- **Optional:** Flask or Streamlit for deployment

---

## 📁 Folder Structure

```
book-recommendation-system/
├── data/
│   └── books.csv
├── notebooks/
│   └── book_recommender.ipynb
├── app/
│   └── recommender_app.py
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 📦 Installation & Usage

```bash
# Clone the repository
git clone https://github.com/yourusername/book-recommendation-system.git
cd book-recommendation-system

# Create a virtual environment
python -m venv venv
source venv/bin/activate  # or venv\Scriptsctivate on Windows

# Install dependencies
pip install -r requirements.txt

# Run notebook
jupyter notebook notebooks/book_recommender.ipynb
```

---

## 📈 Sample Visualizations

- Ratings vs Sales correlation
- Top-rated books by genre
- Genre-wise heatmaps

---

## 🌐 Optional Deployment

You can deploy this using:
- [ ] Flask + HTML UI
- [x] Streamlit: `streamlit run app/recommender_app.py`

---

## 📊 Sample Dataset Format

```csv
book_id,title,author,genre,description,rating,num_ratings,sales,profit
1,The Alchemist,Paulo Coelho,Fiction,"A journey of a shepherd boy.",4.3,2500,50000,12000
2,Atomic Habits,James Clear,Self-help,"Guide to building good habits.",4.7,4000,75000,25000
```

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss.

---

## 🧑‍💻 Author

**Anurag Lenka**  
- [GitHub](https://github.com/anuraglenkaa)  
- [LinkedIn](www.linkedin.com/in/kshama-anurag-lenka-36a945255)  
- Email: anuraglen333@gmail.com

---

## 📜 License

MIT License
