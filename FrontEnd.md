##Meeting 10/11
*	Create Mockups of website UI
*	Logo
    *	    Two V’s or one? 
    *	    We want it to look like a graph
*	We want the first thing the user sees is the search bar, similar to Google
*	Once the user searches, a drop down menu will allow the user to select the company 
    *	    the user can search by stock name or company name (AAPL or Apple)
    *	    Imported companies from NASDAQ
*	After the user chooses the company, they have two choices:
    *	    Catch up on the last week of trends 
        *	    Restricted to one week because of the Twitter API, can we get around this?
    *	    Today’s trend
*	Catching up on the last week page:
    *	    Once the user is on this page, the graph that shows stock price and Google Trends will begin to move/change
        *	    It will display a play back of the past 7 days on the graph
    *	    There will be a timeline and pause button that will allow the user to move the week at his or her own pace
        *	    Possible functionality for the future: a place to change the speed of the graph 
    *	    As the graph plays back, popular Tweets and news articles relating to that company (that were posted at that time) will show at the bottom. 
        *	    If the user is interested in a specific article or tweet that is rotating through, they can favorite it. This will automatically add that company to your dashboard
            *	    How will the user be able to access that article again? 
    *	    There will be a favorite button for the user to save that company to their dashboard
*	Today’s trends will show a current graph of the stock price and google trends with trending twitter and news articles below. 
    *	    There will not be a timeline since it is current
    *	    There will still be a favorite option
*	Dashboard
    *	    This is a place for the registered users to watch their favorite companies
    *	    If a non registered user favorites a company, it is only stored in their dashboard until the browser is closed (similar to shopping cart)
    *	    The dashboard will have the company name, current price per share, percentage points up/down, and a new VestView metric to reflect if its trending currently
*	General	
    *	    A log in or Sign up feature will be on each page
        *	    if the user is signed in, it will have their name instead of “log in” or “sign up”
        *	    To create an account, we will be using OAuth API 
    *	    The logo will be on all pages
*	Things to figure out: 
    *	    How are we going to create this VestView metric? 
    *	    How are we going to display the number of tweets about X company on the page? 
*	<strong>PRIORITY</strong>
    *	    Getting the website up and having the search bar working with NASDAQ companies


