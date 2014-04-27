A crawler is a system that automatically navigates around the web, following links and storing their content, or collecting data about the content at the URIs it visits.

contentMine needs to index scientific journal articles from any and all publishers. There are two ways this could be achieved:

1. w**Crawling from scratch** - we can use a crawler that automatically navigates publishers' sites, collecting pages.
2. **Pre-indexed crawling** - we can use existing indices of articles published as sources of the URLs of journal articles.

The path of least resistance to obtaining the data required is probably to rely initially on pre-indexed sources, but design the crawler in such a way that these sources can be switched for full crawling if necessary.

### Pre-indexed sources

- [JournalTOCs](http://www.journaltocs.ac.uk/). Over 24,000 journals from over 2000 publishers indexed. Only the latest edition of each journal is available. Feeds are consistently structured.
- [Directory of Open Access Journals](http://doaj.org/). ~9700 journals. Back issues are available.