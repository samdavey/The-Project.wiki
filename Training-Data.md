Need to scrape appropriate archive for historic Australian business news articles.

### Sources
* http://www.abc.net.au/news/archive/
 * format: http://www.abc.net.au/news/archive/2016,02,01?page=9
 * Can easily formulate the url of article links to DL
 * Goes back to 2003
 * Need to see if there's a tag for the article category (filtering to 'business' would be nice)
* https://www.businessnews.com.au/Subscribe
* http://www.dailytelegraph.com.au/news/archives
* http://australiabusinessnews.com.au/2016/01/ (Can get the current year articles, but there aren't many)

## abc news archive scrape algorithm
1. Initiate first_date; base_url; page_number
2. For every date from first_date to today:
 1. While response isn't 404:
  1. Download the article at each link on the page
  2. Increment page_number
 


