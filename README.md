# Brand Product Comparison Tool

## 📌 Project Overview

This project is a smart web-based Brand Product Comparison Tool built using Python, Streamlit, FastMCP, Pandas, and SerpAPI. It allows users to compare products between two brands (e.g., Nike vs Puma) using real-time data from Google Shopping.

The system fetches product details such as price, rating, reviews, and store links, and presents them in a structured comparison table along with analytics charts for better insights.

---

## 🚀 Features

* Compare products between two brands instantly
* Real-time data retrieval using SerpAPI
* Displays product price, rating, and reviews
* Structured comparison table using Pandas
* Interactive analytics charts
* User-friendly Streamlit interface

---

## 🛠️ Tech Stack

* Python
* Streamlit
* FastMCP
* Pandas
* SerpAPI

---

## 📂 Project Structure

```
Brand-Product-Comparison/
│── compareprompt.py
│── compareserver.py
│── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/Brand-Product-Comparison.git
cd Brand-Product-Comparison
```

### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 3️⃣ Set Up SerpAPI Key

Create a `.env` file and add:

```env
SERP_API_KEY=your_api_key_here
```

### 4️⃣ Run Backend Server

```bash
python compareserver.py
```

### 5️⃣ Run Streamlit App

```bash
streamlit run compareprompt.py
```

---

## 💡 How It Works

1. User enters two brand names
2. System sends request to SerpAPI
3. Google Shopping data is retrieved
4. FastMCP processes the data
5. Data is structured into a Pandas DataFrame
6. Comparison table and charts are displayed in Streamlit

---


## 🎯 Use Cases

* Product comparison platforms
* E-commerce analytics tools
* Price comparison dashboards

---

## 📢 Future Improvements

* Add filters (price range, rating)
* Support more product categories
* Improve UI/UX design
* Deploy as a web application

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork this repository and submit a pull request.

---

## 📄 License

This project is open-source and available under the MIT License.

---

## 🙌 Acknowledgements

* SerpAPI
* Streamlit
* FastMCP
