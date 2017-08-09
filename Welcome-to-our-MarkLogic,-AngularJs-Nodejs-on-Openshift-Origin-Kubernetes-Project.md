Welcome to the d3v3nvy wiki!
By Edison Macabebe - edmacabebe@gmail.com


Here, we will be discussing mostly the strategies, architectures, patterns, approaches, processes and hacks that we've learned along the way. So stay tuned, watch and also learn from our bumps, trips, falls but most importantly, our breakthroughs -- that we will gladly share.

If by chance, we are able to spend time to provide some diagrams, we will post it here as visual guide. Meanwhile, please be patient with our simple-minded narrative.

First thing that we would like to share is how we broke-up a ready-made prototype quality app from MarkLogic, into a pure - 3-tier architecture. The tiers are as follows:

1. At the backend, is our MarkLogic DB also acting as an Application Server. It can hold data in any format as a document. Each PDF, XlS, XLSX, DOC, DOCX, XML, JSON file will be stored as a document. Depending on how you'll decide, based on your experiences and preferences, structuring your documents in your database is a hit and miss kind of thing. So for us, documents are like files, arranged in folders, much like the way we arrange our documents in our folders and filing cabinets. In order to open your document in MarkLogic, you can use the Query Console, in https://urdomain:8000, select the DB and set the language, e.g. Javascript or XQuery, then type fn.doc(uri) or fn:doc(uri) respectively. The URI(Uniform Resource identifier) in ML corresponds to a unique identifier that can easily find and locate the document stored in the DB. This is quite, a perspective bending approach (considering ML is in the category of enterprise Big-Data, NoSQL DB), especially to those who are used to querying tuples in a relational DB. Note, in spite of the fact that, ML is NO-SQL, the NO actually means "Not Only" and NOT "No" explicitly. With this, you can expect, that there is no single way, wherein which, we could query data in ML.
2. 