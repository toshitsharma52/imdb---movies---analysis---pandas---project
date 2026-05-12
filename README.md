
# IMDb Movie Dataset Analysis

## 📊 Project Overview

This project performs comprehensive data analysis on an IMDb movie dataset using Python's Pandas library. The analysis covers data cleaning, exploratory data analysis, statistical insights, and business recommendations based on movie industry trends.

## 📁 Dataset Information

The dataset contains **19,808 movies** with the following columns:
- `id` - Movie identifier
- `name` - Movie title
- `year` - Release year (1894-2022)
- `rating` - IMDb rating (1.1-9.7)
- `certificate` - Age rating/certification
- `duration` - Movie duration in minutes
- `genre` - Movie genres (multiple, comma-separated)
- `votes` - Number of user votes
- `gross_income` - Box office gross income
- `directors_id` - Director ID(s)
- `directors_name` - Director name(s)
- `stars_id` - Star/actor ID(s)
- `stars_name` - Star/actor name(s)
- `description` - Movie plot description

## 🛠️ Technologies Used

- Python 3
- Pandas - Data manipulation and analysis
- Matplotlib - Data visualization
- Jupyter Notebook/Google Colab - Development environment

## 📈 Analysis Performed

### Data Cleaning & Preparation
1. **Duration Column** - Converted from "175 min" format to integer
2. **Votes Column** - Removed commas and converted to integer
3. **Gross Income Column** - Removed commas and special characters, converted to float
4. **Missing Values** - Checked and handled using median/mean imputation

### Key Questions Answered

#### Basic Analysis
1. **Top 5 Movies by Gross Income**
   - Star Wars: Episode VII - The Force Awakens ($936.7M)
   - Avengers: Endgame ($858.4M)
   - Spider-Man: No Way Home ($804.7M)

2. **Unique Certificates** - 31 different certification types including R, PG-13, PG, TV-MA, etc.

3. **Movies Released by Year** - Peak years: 2018 (736 movies), 2017 (714 movies), 2016 (665 movies)

#### Genre Analysis
4. **Most Common Genres (Combined)**
   - Drama (9,655 occurrences)
   - Action (5,290)
   - Crime (5,244)
   - Comedy (4,641)
   - Thriller (4,231)

5. **Highest Rated Genres**
   - Documentary (7.19)
   - Reality-TV (7.10)
   - Short (7.06)
   - Biography (6.86)

6. **Most Profitable Genre**
   - Music, Romance, Sci-Fi (avg gross: $209.7M)

#### Director & Actor Analysis
7. **Most Prolific Directors**
   - Clint Eastwood (38 movies)
   - Alfred Hitchcock (38 movies)
   - Henry Hathaway (31 movies)

8. **Highest-Grossing Director**
   - Steven Spielberg ($4.25B total)

9. **Highest Hit Rate Director** (≥3 movies, rating >7.5)
   - Alfonso Cuarón (100% hit rate)

10. **Most Frequent Actor**
    - Nicolas Cage (76 movies)

11. **Most Frequent Director-Actor Duo**
    - Clint Eastwood + Clint Eastwood (20 movies)

#### Correlations & Insights
12. **Duration vs Rating** - Weak positive correlation (0.13)
13. **Gross Income vs Rating** - Weak positive correlation (0.16)
14. **Votes vs Gross Income** - Moderate positive correlation (0.63)
15. **Cast Size vs Gross Income** - Very weak correlation (0.03)

#### Business Insights
16. **Sequel Effect** - Sequels earn 84% more than non-sequels ($29.7M vs $16.2M)
17. **Hidden Gems** - 525 movies with high rating (>6.9) but low votes (<1058)
18. **Overhyped Movies** - 32 movies with low rating (<5.3) but high gross (>$124M)

#### Time-Based Analysis
19. **Year with Highest Revenue** - 2021 ($20.45B total)
20. **Rating Trends** - Ratings show slight improvement over time (5.3 in 1894 → 5.48 in 2022)

## 📊 Visualizations Created

1. **Movies by Year Line Chart** - Shows distribution of movies released per year
2. **Average Rating by Year Line Chart** - Tracks rating trends over time
3. **Rating Distribution Histogram** - Shows frequency distribution of movie ratings
4. **Top 10 Actors Bar Chart** - Horizontal bar chart of most frequent actors
5. **Year vs Rating Scatter Plot** - Relationship between release year and ratings

## 💡 Business Recommendations

### Ultimate Investment Strategy
Based on comprehensive data analysis, the recommended movie to fund would be:

**A SEQUEL in the MUSIC, ROMANCE, or SCI-FI genre**

**Key Findings Supporting This Decision:**
- Sequels earn **84% more** on average than non-sequels
- Music, Romance, Sci-Fi genre combination generates highest average gross ($209.7M)
- Partner with proven directors like Alfonso Cuarón (100% hit rate)

## 🚀 How to Run

1. **Clone the repository**
```bash
git clone <repository-url>
cd imdb-analysis
