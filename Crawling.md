The strategy for crawling will depend on the structure of the target documents. Many publishers use internally consistent (implicit) structure within their articles and journals and some (e.g. BioMedCentral) use the same structure for all their articles. Others (e.g. Wiley, who have acquired scholarly publications) may have many different styles on a per-journal basis.

**_YOU CAN [[CONTRIBUTE]] BY DESCRIBING THE FORMAT OF YOUR FAVOURITE JOURNAL_**

We have found at least the following structures and strategies (note that there is often little standardisation in the content or metadata):
* **RSS feed** created by the publisher. This is ephemeral and normally provides a regularly updated list of new articles. Either the new list replaces the old one (perhaps on a daily or weekly basis) or the older articles "drop off" to make space for newer ones.

Crawling an RSS feed (based on XML) is relatively easy as there are a relatively small numbers of possible formats. However it is difficult to revisit ancient RSS content.
* **Hierarchical TableOfContents (ToC)**. Some publishers (e.g. Acta Crystallographica (IUCr), Elsevier, BioMedCentral) create a complete hierarchy of content such as :
 1. Journal
 2. Year
 3. Issue (especially where there is still print)
 4. Article.

For example we have created a [hierarchical table for crystallographic data in Crystaleye](http://wwmm.ch.cam.ac.uk/crystaleye/summary/index.html). Try it; This is easy and meaningful to browse and is (normally) permanent.

* **Linked lists**. Some publishers (e.g. [[PLoS]]) provide a [[Landing Page]] with (maybe 5-25) recent articles and a link to "Next Page" or "Older Entries". In theory all the content can be retrieved by this means, although we have found duplication and missing entries. Sometimes the linked lists are updated daily and comprehensive retrieval can be fragile.

* **Publisher identifiers**. [[PLoSONE]] appears to number its papers from 0000001 upwards. It is therefore possible to create the predicted URLs of documents for each article (this is fragile but is sometimes the only way forward).

* **Donated/archived lists of identifiers or resources**. A number of authorities [[PMC]],[[EuropePMC]], [[arXiv]], publish lists of article metadata. This is robust but does not normally cover all domains (they are all selective as to disciplines covered). These authorities allow the metadata to be re-used but may have technical restrictions on when and how it can be accessed. Note that re-using commercial services such as CrossRef or Mendeley without permission may breach laws.

### Per-journal  crawling
Every publisher uses different ways of publishing on the web - [[Landing page]]s vary hugely, often Javascript is used to load HTML in sequential chunks, and there is often much material irrelevant to the machine (e.g. adverts). Each variant will require a separate crawler. 

The [```wget``` command](http://en.wikipedia.org/wiki/Wget) (which follows every link on a site recursively) is NOT recommended for article crawling. We have written a general crawling framework (https://bitbucket.org/petermr/crawler) which abstracts the crawling process (and also the [[Scraped | Scraping]] material). We hope that with some journals is is possible to configure a crawler without amending the code.

There is great potential here for the community to [[CONTRIBUTE]] towards an [[Open Bibliography]].