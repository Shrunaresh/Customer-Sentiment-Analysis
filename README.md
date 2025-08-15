**📊 Customer Sentiment Analysis – Flipkart iPhone 15 Reviews**
**Project Overview**

This project performs web scraping, cleaning, and sentiment analysis on Flipkart iPhone 15 reviews.
It extracts customer names, ratings, and review text, processes the data, and uses TextBlob to determine sentiment polarity and subjectivity.

**Features**
Automated Web Scraping – Uses Selenium & BeautifulSoup to scrape reviews from multiple pages.
Data Cleaning – Removes unwanted text like "READ MORE" and standardizes customer names.
Text Preprocessing – Splits reviews into sentences for more accurate sentiment scoring.
Sentiment Analysis – Calculates polarity and subjectivity for each review.
Custom Sentiment Labels – Categorizes reviews as Extremely Positive, Positive, Neutral, Negative, Extremely Negative.
Export to Excel – Saves cleaned and analyzed data for further use.

**Technologies Used**
Python
Selenium & webdriver-manager (Dynamic web scraping)
BeautifulSoup (HTML parsing)
Pandas & NumPy (Data processing)
TextBlob & NLTK (Sentiment analysis)
Matplotlib & Seaborn (Data visualization) (optional for later)

**Project Workflow**
Scraping
Fetches multiple pages of Flipkart reviews using Selenium.
Stops automatically when no reviews are found.
Cleaning & Preprocessing
Removes extra text, formats names, and splits reviews into sentences.
Sentiment Analysis
Calculates polarity and subjectivity.
Assigns custom sentiment labels based on average polarity.
Saves final dataset to iphone15_reviews.xlsx.

# Clone the repository
git clone https://github.com/yourusername/customer-sentiment-analysis.git

# Navigate to project folder
cd customer-sentiment-analysis

# Install required libraries
pip install -r requirements.txt

**How to Run**
# Run the Jupyter Notebook
jupyter notebook "Customer Sentiment Analysis Shreya.ipynb"
Or execute as a Python script (if converted).

**Example Output**
CUSTOMER NAME	RATING	REVIEW	Average_Polarity	Sentiment
John Doe	5	Amazing phone, super fast!	0.85	Extremely Positive
Jane Smith	2	Not worth the money.	-0.6	Negative

**Lessons Learned**
Dynamic content requires Selenium over static requests.
Using webdriver-manager avoids ChromeDriver issues.
Custom sentiment thresholds improve classification accuracy.
Adding stop conditions prevents unnecessary scraping.
