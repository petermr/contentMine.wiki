Supplemental Information/Data/Material etc. (also known as Supporting Data/Information/Material, or SI) are files associated with an [[Article]] which are part of the relevant scientific process, but are not included in the textual body of the paper but mounted on the web. This is largely a hangover from the (still-current) print metaphor and practice varies very widely. Some publishers (such as crystallography) require supporting experimental data ; others such as Journal of Neuroscience expressly forbid it.

Open Access publications (should) always display SI. Some toll-access publishers (such as the American Chemical Society) mount SI openly visible on their website and point to it from the [[Landing Page]]. Others (such as some Elsevier and Wiley journals) have the SI behind the [[Paywall]]. 

SI can take many forms. Sometimes it is metadata (such as a very large list of authors and affiliations) but it is normally part of the experimental protocol or results. This can include:
* methodology (e.g. protocols, recipes)
* experimental actions 
* observations
* output from instruments
* results of calculations
* analysis of data
* summary of findings
* lists of references/citations used in the paper

## File types and formats
There are no general standards for SI, although some journals may require specific formats (such as the Int. Union of Crystallography's CIF file). The problem is roughly divided into [[Syntax]] and [[Semantics]] (both are poorly supported).

###Syntax
The commonest [[Syntax]]es are:
* ```*.txt``` Plain text (hopefully ASCII or Unicode). There is no specific format. 
* ```*.doc``` [[DOC]] or DOCX (the XML equivalent). Although this is formally an international Standard in practice these are often Microsoft-specific. Running text (and possibly XML) can normally be extracted from DOC files but it can have an arbitrary [[Document Structure]] as it is usually created by hand-editing.
* ```*.csv``` [[CSV]] for tables. "Comma-Separated Values" is a very common format, but without a clear standard and so difficult to write a general parser. 
* ```*.xls``` [[Excel]]. A spreadsheet format from Microsoft which may include MS-specific components. A complete Excel document may be very complex with multiple worksheets and executable code. 
* ```*.pdf``` [[PDF]]. This can be almost anything. It is widely used for "publishing" data , calculations, instrumental output, etc. which are largely destroyed for machine understandability.
* ```*.cif``` [[CIF]]. The crystallographic information file, a rare example of an excellent semantic approach to capturing scientific information.