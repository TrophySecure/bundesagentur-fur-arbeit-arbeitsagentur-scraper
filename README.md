[Bundesagentur Fur Arbeit Arbeitsagentur Scraper](https://apify.com/lexis-solutions/bundesagentur-fur-arbeit-arbeitsagentur-scraper?fpr=data)

# Arbeitsagentur Scraper

![Arbeitsagentur Scraper](https://images.apifyusercontent.com/Xepl59YmIYXkgLice90F0vziRkPlTdOL_F7YbPkLqyo/w:1800/cb:1/aHR0cHM6Ly9sZXhpcy1zb2x1dGlvbnMtYXBpZnkuZnJhMS5jZG4uZGlnaXRhbG9jZWFuc3BhY2VzLmNvbS9iYW5uZXJzL2FyYmVpdHNhZ2VudHVyLnBuZw.webp)

## 🔎 What is the Arbeitsagentur Scraper?

The Arbeitsagentur Scraper is a web scraping tool that allows you to scrape Arbeitsagentur jobs. This actor uses the provided search query to fetch relevant job listings and extracts specific fields of interest.

## 🧾 What data can the Arbeitsagentur Scraper extract?

The Arbeitsagentur Scraper can extract the following data from Arbeitsagentur search results:

- Company Name
- Contract Duration
- Description Text
- Job Type
- Location
- Main Job
- Salary Note
- Title
- Employer Address

## 💼 What use cases does the Arbeitsagentur Scraper?

The Arbeitsagentur Scraper is a web scraping tool used for collecting data from the online portal of the Bundesagentur für Arbeit (Federal Employment Agency) in German. It allows users to scrape jobs posted in the website according to predefined queries.

Use Cases:

- **Job Aggregation Services**: Websites like Indeed, Monster, and Glassdoor aggregate job listings from multiple job boards and company websites into a single platform. Scraping data from these sources helps keep job aggregator sites up-to-date with fresh job data.
- **Market Research and Analysis**: Job data can be analyzed to identify job trends and understand the labor market. Researchers and analysts use this information to make informed decisions.
- **Recruitment and Talent Acquisition**: Companies can track competitors’ open positions and compensation packages. This competitive intelligence gives them an edge in hiring quality candidates.
- **Competitive Intelligence**: Scraping job postings allows you to monitor competitors’ hiring activities, providing insights into their strategies and talent needs.
- **Salary Analysis and Benchmarking**: Collecting salary data from job postings helps companies benchmark their compensation packages against industry standards.
- **Economic and Labor Market Research**: Researchers use job data to study economic trends, employment rates, and workforce dynamics.
- **Career Counseling and Planning**: Job seekers can analyze job postings to plan their career paths and identify relevant opportunities.
- **HR Technology and Software Development**: Job data fuels the development of HR software and tools, enhancing recruitment processes.

## 📖 How to use the Arbeitsagentur Scraper?

1. Create a free Apify account
2. Open Arbeitsagentur Scraper
3. Add either a position with or without a location or start url from a search on Arbeitsagentur
4. Click Start and wait for the results
5. Download the results in JSON, XML or CSV format or connect the actor to your backend via API

Note: For best stability, set the actor Memory to at least 2 GB (2048 MB) in the Apify run settings.

## 📥 Input

To run the actor, simply enter either a:

- **Search URL** - the URL of the search you want to scrape (e.g. [https://www.arbeitsagentur.de/jobsuche/suche?angebotsart=1&was=Softwareentwickler%2Fin&wo=Berlin&umkreis=25](https://www.arbeitsagentur.de/jobsuche/suche?angebotsart=1&was=Softwareentwickler%2Fin&wo=Berlin&umkreis=25))
- **Position** - the name of the position you want to search for (e.g. Softwareentwickler)
- **Location** (optional) - the name of a location here you want to look for the position (e.g. Berlin)
- **Maximum number of items** - the maximum number of items to scrape. The actor will stop when it reaches this limit (e.g. 10)
- **Proxy configuration** - choose between default proxy settings, Apify's RESIDENTIAL proxy or a custom proxy URL

> **Note:** If `startUrls` are provided, they take precedence over `position` and `location`. The actor will only build a search URL from `position`/`location` when no `startUrls` are given.

## 📤 Output

The results are stored in the default dataset associated with the actor. Each item is an ad, having the following format:

| Field | Type | Description | Possible Values |
| --- | --- | --- | --- |
| `contractDuration` | `string` | Duration of the employment contract | `KEINE_ANGABE` – Not specified   `UNBEFRISTET` – Permanent   `BEFRISTET` – Fixed-term |
| `jobType` | `string` | Type of employment offer | `ARBEIT` – Regular employment |

```
{
  "allianzpartnerName": "Jobbörse-direkt.de - Maxime Media GmbH",
  "allianzpartnerUrl": "www.jobboerse-direkt.de",
  "url": "https://www.arbeitsagentur.de/jobsuche/jobdetail/12513-0007597600-S",
  "cipherNumber": null,
  "employerName": "A. u. K. Müller GmbH & Co. KG",
  "contractDuration": "UNBEFRISTET",
  "contractDurationMonths": null,
  "contractDurationLimitedTo": null,
  "descriptionText": "Teilen Sie unsere Faszination ... Jetzt bewerben",
  "employerCustomerNumberHash": null,
  "entryPeriod": "2025-07-01",
  "externalURL": "https://www.jobboerse-direkt.de/stellenangebote/Werkzeugmechaniker-m-w-d-im-Bereich-CAM-Programmierung-7597600",
  "isExternal": true,
  "isDisabilityRequired": false,
  "isFullTime": true,
  "isMarginalEmployment": false,
  "isPartTimeAfternoon": false,
  "isPartTimeEvening": false,
  "isPartTimeFlexible": false,
  "isPartTimeMorning": false,
  "isPrivateAgency": false,
  "isTemporaryEmployment": false,
  "isWorkFromHome": false,
  "jobType": "ARBEIT",
  "location": "40595, Düsseldorf, NORDRHEIN_WESTFALEN, DEUTSCHLAND",
  "mainJob": "Helfer/in - Feinmechanik, Werkzeugbau",
  "nightOrWeekendShift": false,
  "publishingStartDate": "2025-07-01",
  "referenceNumber": "12513-0007597600-S",
  "salaryNote": "KEINE_ANGABEN",
  "startDate": "2025-07-01",
  "title": "Werkzeugmechaniker (m/w/d) im Bereich CAM-Programmierung",
  "applicationEmail": null,
  "firstPublicationDate": "2025-07-01",
  "lastUpdatedAt": "2025-07-19T21:17:22.000",
  "employerAddress": "Berliner Platz 2, 53111 Bonn, DEUTSCHLAND",
  "employerWebsite": null,
  "employerIndustry": null,
  "employerFirmSize": null
}
```

## How many results can I scrape?

The search an infinite scroll pagination system. This means that the actor will keep adding new jobs until it reaches the last results or it reaches the maximum number of results specified on the input.

## Why use the Arbeitsagentur Scraper?

- ⚡️ **Fast** - The scraper is fast and efficient, allowing you to scrape items in a programmatic way.
- 🤙 **Easy to use** - The scraper is easy to use and requires no coding knowledge. All you need to do is input the query you want to scrape and the scraper will do the rest.
- ☑️ **Well-Maintained** - The scraper is maintained by the Lexis Solutions team, ensuring that it is always up-to-date and working properly.

## FAQ

- **Is Scraping Arbeitsagentur Legal?**

The current scraper only scrapes public data from Arbeitsagentur. This means that the data is publicly available and can be accessed by anyone. However, we recommend that you check Arbeitsagentur's Terms of Service before using the scraper.
- **How much does it cost?**

The cost for using the Arbeitsagentur Scraper is shown on the top of this page. You can also check the Apify Store page for more information.

---

## Need to scrape other job boards in Europe?

- UK 🇬🇧

- [Reed.co.uk Scraper](https://apify.com/lexis-solutions/reed-co-uk-scraper)
- [TotalJobs Scraper](https://apify.com/lexis-solutions/totaljobs-scraper)
- France 🇫🇷

- [HelloWork Scraper](https://apify.com/lexis-solutions/hellowork-scraper)
- Netherlands 🇳🇱

- [Werk.nl Scraper](https://apify.com/lexis-solutions/werk-nl-scraper)
- Sweden 🇸🇪

- [Arbetsformedlingen Scraper](https://apify.com/lexis-solutions/arbetsformedlingen-se-scraper)

👀 p.s.

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

## Support Our Work 💝

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!