# General Idea

Sloader should help to load data from very different apis and store the results somewhere (e.g. as JSON in Azure Blob Storage(

## Component: SloaderRunner

With a given config the 'SloaderRunner' should start the various Crawler and store the results.

## Component: Crawler

Each 'source' has it's own crawler. 
Currently shipped:

* FeedCrawler (incl. Comments-Count & Facebook & Twitter Shares)
* TwitterTimelineCrawler
