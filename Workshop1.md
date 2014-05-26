Content Mining Workshop Package #1 
===================

**one day Hands-on Workshop** 

"Mining the literature for evolutionary trees"

The workshop will be suitable for anyone interested in biological science and not frightened of installing and running pre-prepared programs and data. The first event will be limited to 25 participants. The theme is very simple evolutionary biology [Tree of Life]](http://en.wikipedia.org/wiki/Tree_of_life_%28biology%29) and [[http://en.wikipedia.org/wiki/Phylogenetic_tree]] which should be generally familiar to everyone. At least 10,000 trees are computed per year and we'll focus on finding and interpreting them.

NOTE: We will explain everything you don't understand! And you aren't expected to **write** software (unless you want to). Since the subject is evolutionary trees, we'll start with a few minutes getting you [to create one](Computing Phylogenies) for your favourite animals.

The aim is to :

* introduce the idea of Content Mining (start with a manual [[DocumentAnalysis]] task)
* become familiar with a prepared package (AMI) for 
 - [[Crawling]] see [[CrawlingWorkshop]]
 - [[Scraping]] see [[ScrapingWorkshop]]
 - [[Extracting content]] see [[ExtractingWorkshop]]
 - [[Phylogenetic Tree]]s see [[PhylogeneticWorkshop]]
* introduce methods (all pre-prepared) for processing scientific papers.
  - data extraction from images [[ComputerVisionForScience]].
  - data extraction from [[NaturalLanguageProcessing]]  
  - data extraction from [[Table]]s
  

We will provide:
(a) crawlers to create a daily feed (e.g. on PLoSONE)
(b) scrapers to extract files from this
(c) regular expression engines for extracting concepts and entities from text
(d) simple computer vision software for Figures 

We will also explain the background including the concept of Open, licensing aspects and crawling etiquette. We shall then form into small groups, with a deliberate mixture of skills and work through the following prep-prepared tasks:

* deploy crawlers for a subset of the literature, Each group may take different targets to avoid hitting servers too hard.
* deploy scrapers to retrieve, fulltext, XML, epub and supplemental information files
* use regexes to extract facts from scraped material. 
* retrieve semantic information from simple graphs, chemistry and phylogenetic trees

There is considerable scope for groups to develop their own extensions - e.g. regexes for other categories (licensing, grant numbers, institutions, etc.) We'll also discuss the way in which the system might be further developed.

All software, materials and data are completely Open (Apache2, CC-BY, CC0).

### some tasks at 2014-05-22


2014-05-27 Tuesday (in Budapest). 1-hour workshop ("DogFood") session - 75 mins. I would like to:

* give participants a hands on paper markup exercise (need interesting and easy papers  about species/places/dates from BMC or PLoS). I'll do the rest * [ALL]
* demonstrate *some* crawling. This could be online, primarily demo'ed by me or links to existing resources. [RSU]. This needs to be fleshed out for Vienna
* demonstrate some scraping. [RM] Maybe a manual exploration by the delegates of what they can find on a single article site (e.g. PDF, XML, HTML, etc. ). 
* get the delegates to run a simple visitor for species and create a few simple terms/regexes for the concepts they have found in the first exercise.

Vienna Workshop. 2014-06-05

* paper markup exercise (this sets the scene for everything later)
* run crawlers for Open journals [RSU]. Limited journal scope 
* run scrapers for list of DOIs in BMC/PLoS (RM + PMR). extract set of HTML files
* run visitors over HTML files in directories with command line tools. Output as CSV. delegates to do simple spreadsheet analysis. (Open Office, Google, Excel)

PMR will demo image analysis but we probably aren't quite robust enough to distribute it.

