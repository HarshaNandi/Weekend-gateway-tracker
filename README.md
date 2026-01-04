# 🧭 Weekend Gateway Tracker

A Python-based project that ranks the best weekend travel destinations from a given source city using distance, Google ratings, and popularity.

---

## 🚀 Tech Stack
- Python  
- Pandas  
- Geopy  
- Jupyter Notebook  

---

## 📂 Project Structure
- `Weekend gateway tracker.ipynb` – Main notebook
- `Top Indian Places to Visit.csv` – Dataset
- `README.md` – Project documentation

---

## 📊 Dataset
The dataset contains information about popular tourist destinations in India, including:
- State
- City
- Tourist Place Name
- Type
- Google Review Rating
- Number of Google Reviews (in lakhs)

---

## ⚙️ How It Works
The algorithm:
- Takes a **source city** as input
- Calculates distance to all destinations
- Normalizes distance, rating, and popularity
- Computes a weighted final score
- Ranks destinations based on the score

---

## 📈 Scoring Formula
