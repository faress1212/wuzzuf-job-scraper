# Wuzzuf Job Scraper

A web scraping project that extracts job listings from Wuzzuf.net: job title, company, location, and the listing link. Built with Python, requests, and BeautifulSoup.

I made it because I was looking at the Egyptian job market myself and wanted the listings in a structured form I could analyze with Pandas.

## How to run

```bash
pip install -r requirements.txt
python main.py
```

## Note

Wuzzuf uses CSS-in-JS, so its class names are auto-generated and can change when the site updates. If the scraper returns nothing, the selectors need to be checked against the current page HTML. That is the fragile part of any scraper.
