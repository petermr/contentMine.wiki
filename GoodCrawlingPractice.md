Good Crawling Practice
======================

There are not many absolutes here - we may distinguish between those who generally welcome crawlers and those who don't. The following are universal:

* **don't overload the crawled server**. It's difficult to give a clear guideline but an interval of 10 seconds between requests shouldn't cause overload / denialOfService. WE'll post websites which have clear numbers.

* **don't blindly follow every link on a page recursively** (i.e. don't try to downoad the whole site with one `wget` command (which can be set to follow every link in every linked page and so on). This can go on for a very long time and may also lead to infinite loops.

* **don't write your own crawler unless you know what you are doing**. It's not rocket science but it's easy to set off a job that never terminates.

* **keep a log of what you have downloaded**. Downloads occasionally fail and you may wish to re-try them a small number of times (not mindlessly for ever). Also if the site owner challenges what you have done it can be useful to have clear records.
