The strategy for crawling will depend on the structure of the target documents. Many publishers use internally consistent (implicit) structure within their articles and journals and some (e.g. BioMedCentral) use the same structure for all their articles. Others (e.g. Wiley, who have acquired scholarly publications) may have many different styles on a per-journal basis.

**_YOU CAN [[CONTRIBUTE]] BY DESCRIBING THE FORMAT OF YOUR FAVOURITE JOURNAL_**

We have found at least the following structures and strategies (note that there is often little standardisation in the content or metadata):
* **RSS feed** created by the publisher. This is ephemeral and normally provides a regularly updated list of new articles. Either the new list replaces the old one (perhaps on a daily or weekly basis) or the older articles "drop off" to make space for newer ones.

Crawling an RSS feed (based on XML) is relatively easy as there are a relatively small numbers of possible formats. 
* **Hierarchical TableOfContents (ToC)**. Some publishers (e.g. Elsevier, BioMedCentral) create a complete hierarchy of content such as :
 1. Journal
 2. Year
 3. Issue (especially where there is still print)
 4. Article.

For example we have created a [hierarchical table for crystallographic data in Crystaleye](http://wwmm.ch.cam.ac.uk/crystaleye/summary/index.html). Try it; This is easy and meaningful to browse.  