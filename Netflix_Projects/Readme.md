# 🎬 Netflix Streaming Insights  
*Data Analysis on Global Netflix Titles*

## 📖 Project Overview  
This project explores the **Netflix Titles dataset** to uncover insights about the content available on Netflix, including trends in **movies vs. TV shows**, **popular genres**, **release years**, and **geographic distribution**.  
The goal is to understand **how Netflix’s content library has evolved over time** and gain insights that could guide **content strategy and audience preferences**.

---

## 📁 Dataset Description  
**File:** `netflix_titles.xlsx`  
**Source:** [Netflix Titles Dataset](https://www.kaggle.com/shivamb/netflix-shows)

| Column | Description |
|--------|-------------|
| `show_id` | Unique identifier for each title |
| `type` | Movie or TV Show |
| `title` | Name of the movie/show |
| `director` | Director of the title |
| `cast` | List of main actors |
| `country` | Country of production |
| `date_added` | Date it was added to Netflix |
| `release_year` | Year the title was released |
| `rating` | Content rating (e.g., TV-MA, PG-13) |
| `duration` | Length of movie or number of seasons |
| `listed_in` | Genre or categories |
| `description` | Short summary of the title |

---

## 🧰 Tools and Libraries Used  
- **Python 3.x**
- **Pandas** – for data cleaning and manipulation  
- **NumPy** – for numerical computations  
- **Matplotlib** & **Seaborn** – for data visualization  
- **Jupyter Notebook** or **VS Code** – for running and documenting analysis  

---

## 🧹 Data Cleaning Steps  
1. Loaded dataset from Excel file (`netflix_titles.xlsx`)  
2. Checked for missing and duplicate values  
3. Filled or removed missing data in key columns (e.g., `country`, `rating`)  
4. Converted date columns (`date_added`) to datetime format  
5. Extracted **month** and **year** for trend analysis  
6. Split multi-category fields like `listed_in` for deeper insights  

---

## 🔍 Exploratory Data Analysis (EDA)

### 1. Content Distribution  
- Compared the number of **Movies vs TV Shows**  
- Found that **Movies** dominate the Netflix catalog  

### 2. Temporal Analysis  
- Analyzed how content addition has evolved over the years  
- Identified peak years for new releases  

### 3. Genre Analysis  
- Visualized top genres (e.g., Dramas, Comedies, Documentaries)  
- Found common overlaps in genre combinations  

### 4. Country Insights  
- Mapped countries producing the most Netflix titles  
- USA and India are leading contributors  

### 5. Ratings and Audience Demographics  
- Analyzed content ratings (TV-MA, PG-13, etc.) to see audience focus  
- Found Netflix targets primarily **adult audiences**  

---

## 📊 Visualizations
Some example plots created:  
- 📈 Number of releases per year  
- 🌍 Titles distribution by country  
- 🎭 Top 10 most common genres  
- 🎞️ Content type (Movie vs TV Show) breakdown  
- ⭐ Ratings distribution  

Each visualization helps explain **how Netflix structures and expands its content library** globally.

---

## 💡 Key Insights  
- **Movies** make up about **70%** of the Netflix library.  
- **2018–2020** saw a sharp rise in new content additions.  
- **United States** and **India** are top producers of Netflix titles.  
- The most popular genres are **Dramas**, **Comedies**, and **International Movies**.  
- Netflix focuses heavily on **adult and mature content ratings**.  

---

## 🧠 Future Work  
- Build **machine learning models** to predict a title’s **popularity** or **type**.  
- Create an **interactive dashboard** using Power BI or Plotly.  
- Perform **sentiment analysis** on title descriptions.  

---

## ⚙️ How to Reproduce the Analysis  

1. Clone the repository:  
   ```bash
   git clone https://github.com/yourusername/netflix-streaming-insights.git
   cd netflix-streaming-insights

   
