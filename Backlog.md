#### For use case: 
### View stock and social media information for a specified company.
***

**Frontend Team:**
* Complete: Input company name/symbol with autocomplete to search for/find a company
* Complete: Picking a company from search, pull up basic stock data view (30 Days, 1 Day, or something along those lines)
* Complete: Be able to play a history of stock prices for companies
* Waiting on Data Eng: Chart of number of tweets per day -- rate of change, total number of tweets per day
* Waiting on Data Eng: Chart of number of followers per day -- rate of change, total number
* Dependent on Google Trend API Limits: Chart Google Trends data (search per day on Google for a company)
* Waiting on Data Eng: Chart Twitter sentiment -- positive vs negative

**Backend Team**
* Complete: Setup Twitter API
* Complete: Scrap Twitter Tap and make customer Twitter API to replace it
* Complete: Create capped collections that automatically empty tweets when collection is too full
* Complete: Google News API Setup
* Complete: Setup Google Trends API
* Complete: Setup Yahoo Finance API
* Complete: Setup MongoDB to store Twitter, Google Trends, and Yahoo Finance data
* Complete: Setup Flask for internal REST API
* Complete: Enable MongoDB Compass GUI

**Data Engineering Team**
* Complete: Analyze Tweet stats per company
* Complete: Analyze Tweet sentiments per company
* Removed: Analyze Tweet keywords per company
