# NBC News Scraper with Selenium

This project demonstrates how to scrape news articles from NBC News using Selenium in Python.  
It collects title, link, image, publication date, and full text for articles across multiple categories.

---

## 📝 Features

- Scrapes multiple news categories:
  - Politics
  - Business
  - World
  - U.S. News
  - Sports
- Collects data for a specified number of articles per category
- Saves results to an Excel file
- Written entirely using Selenium
- Step-by-step code organized for Jupyter Notebook

---

## ⚙️ Requirements

Make sure you have the following installed:

```bash
pip install pandas
pip install selenium
```

You also need Chrome and ChromeDriver installed.
Download ChromeDriver matching your Chrome version: ChromeDriver Downloads


## How to Run
Open nbc_news_scraper.ipynb in Jupyter Notebook.
Run each cell sequentially:
- Cell 1: Import libraries
- Cell 2: Setup WebDriver
- Cell 3: Define base URL and categories
- Cell 4: Scrape news articles (main loop)
- Cell 5: Close browser
- Cell 6: Save data to Excel
- After completion, check nbc_news_selenium.xlsx for all scraped articles.
Tip: For testing purposes, you can reduce the number of articles per category to speed up scraping.

## 📊 Data Output

The Excel file contains the following columns:

| Column    | Description                       |
|----------|-----------------------------------|
| category | News category (politics, sports…) |
| title    | Article title                     |
| link     | URL of the article                 |
| image    | URL of the main image (if any)    |
| datetime | Publication date and time          |
| text     | Full article text                  |

## 🔗 References
NBC News
