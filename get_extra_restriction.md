<!--
https://github.github.com/gfm/
https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github
https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/
https://docs.gitlab.com/ee/user/markdown.html	
https://github.blog/2022-02-14-include-diagrams-markdown-files-mermaid/
https://mermaid.live/
https://rmoff.net/2023/07/19/blog-writing-for-developers/
-->

https://github.com/search?q=repo%3Adjango%2Fdjango%20%22get_extra_restriction%22&type=code
https://docs.djangoproject.com/en/2.0/ref/models/querysets/#filteredrelation-objects
 
<!--
whose generic sql query building functionality is encompassed in a Filter Group (which, in Quorum parlance, is a collection of filters for a specific dataset's Filter Set) that is shared between four separate datasets (Contacts, PAC Organizations, Elections, and Transactions)

After the purchase, we erroneously continued building a bespoke, parallel, "new" implementation in python/django/postgreSQL, but after 2+ years of development, two facts were painfully clear:

1) hubris of a relatively unknown startup to think that they could fundamentally disrupt a 30+ year old regulatory compliance industry
2) state filing was just as, if not more, important than federal filing — we had fundamentally misaligned on this
-->


While working on the search functionality for the [Quorum PAC](https://www.linkedin.com/posts/quorum-analytics-inc-_managing-a-pac-means-balancing-fundraising-activity-7254854472986701824-nZX8?utm_source=share&utm_medium=member_desktop) [(video)](https://www.youtube.com/watch?v=A6YDZsnMijA) ("QPAC") Transaction feature, I ran into a problem — it was too slow. I had already designed, written, and optimized the Django QueryMethod query, but when I applied a trivial Transaction date range filter in the Contact dataset of a test account with 300-400k extant Transactions, the query took ~20+ seconds to resolve. To make matters worse, in the Transactions dataset, when we submitted a "Power Search" with a trivial non-boolean query, the query took ~50+ seconds to resolve.

After a collaborative debugging session with `ipdb`, `EXPLAIN ANALYZE`, and https://explain.depesz.com/, we narrowed down the source of the issue to how the Postgres query planner was planning the final query being executed. Some brief history — Quorum's PAC feature is a new frontend for the Cision Vocus PAC software, which is a 25+ year old C#/mySQL product. At Quorum, we had previously attempted to rewrite all of the functionality already contained within Cision Pac ("PACC" — Pac Classic) _before_ purchasing/acquiring Cision PAC. 

we noticed that, while we had been correctly filtering on the  the `INNER JOIN ... ON` 

# Screenshots
![Screenshot 2024-10-03 at 12 32 02 PM](https://github.com/user-attachments/assets/3a06f7e1-9601-4e52-aca8-2ea6bfc0e81f)
![Screenshot 2024-10-03 at 12 31 26 PM](https://github.com/user-attachments/assets/eb1d39dc-b93f-4f87-a800-c31cd33f259e)

# Query Plans
- https://explain.depesz.com/s/OdtS
- https://explain.depesz.com/s/UrAJ
- https://explain.depesz.com/s/THxK