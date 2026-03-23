# Dynamic Time Warping (DTW) for Time Series Comparison  
*A Python-based application for measuring similarity between time series using real financial data.*

This project implements **Dynamic Time Warping (DTW)** to compare two time‑series segments of Google stock prices, demonstrating how DTW can quantify temporal similarity and reveal structural differences in financial behavior over time. The application includes data preprocessing, DTW computation using `fastdtw`, and visualization of alignment paths.

---

## 📌 Project Overview
Time‑series comparison is essential in finance, forecasting, anomaly detection, and trend analysis. Traditional distance metrics (like Euclidean distance) fail when sequences vary in speed or alignment. **Dynamic Time Warping** solves this by allowing flexible, nonlinear alignment between two sequences.

This project:
- Loads real Google stock data (2015–2025)
- Extracts two distinct time windows for comparison
- Computes DTW distance using `fastdtw`
- Visualizes the alignment path between the two series
- Interprets the structural differences between the time periods

---

## 📊 Dataset
- **Source:** Google Stock Data (Kaggle, 2025)  
- **Time Range:** 2015–2025  
- **Variables Used:** Date, Closing Price  
- **Time Windows Compared:**  
  - **Series A:** 2015–2019  
  - **Series B:** 2020–2025  

These windows were chosen to compare pre‑2020 market behavior with the more volatile post‑2020 period.

---

## 🧠 Methodology
### 1. Data Preprocessing
- Convert date column to datetime  
- Sort chronologically  
- Extract two time windows  
- Reshape data for DTW input  

### 2. DTW Computation
- Implemented using the `fastdtw` library  
- Computes approximate DTW distance efficiently  
- Produces both:
  - **DTW distance score**
  - **Alignment path**

### 3. Visualization
- Plots both time series  
- Overlays alignment path  
- Highlights structural differences  

---

## 📈 Results
The DTW analysis revealed:

- **DTW Distance:** 68,744.10  
- **Alignment Path Length:** 1,469  

These values indicate **substantial dissimilarity** between the two time windows.

### Interpretation
- **2015–2019:**  
  - Stable closing prices  
  - Range: ~20–80  
  - Low volatility  

- **2020–2025:**  
  - Much wider price range (50–170)  
  - Two major peaks (indices ~400–500 and ~1000–1100)  
  - Reflects major market events and shifts in investor behavior  

The DTW alignment path includes many long-distance alignments, emphasizing structural differences between the two series.

---

## 🧩 Obstacles & Skills Gained
### Challenges
- Reshaping the dataset for DTW input  
- Handling widget logic for the UI layer  
- Integrating file upload functionality  

### Skills Acquired
- Debugging time‑series preprocessing  
- Understanding DTW mechanics and alignment logic  
- Building interactive Python UI components  
- Applying DTW to real‑world financial data  

---

## 🛠️ Technologies Used
- Python  
- `fastdtw`  
- `pandas`  
- `matplotlib`  
- Jupyter Notebook / Google Colab  

---

## 📁 Project Files
- `DTW_Application.ipynb` — main notebook with DTW implementation  
- `google_stock_data.csv` — dataset used for analysis   
- `README.md` — project documentation  

---

## 📚 References
Bringmann, K., Fischer, N., Van Der Hoog, I., Kipouridis, E., Kociumaka, T., & Rotenberg, E. (2024). *Dynamic dynamic time warping.*  
Google Stock Data 2025. Kaggle.  
Timeseriesflattener Tutorial.  
