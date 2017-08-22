By [Edison Macabebe](edmacabebe@gmail.com) || [look me up in my linkedin](https://www.linkedin.com/in/edison-macabebe-31709b35/)

When it comes to enabling MarkLogic's Indexes in order to alleviate our "Search" requirements that fetches results in blazing sub-second speeds, setting up one type of index is just like barely touching the surface of indexing iceberg. MarkLogic's index tools comes in various types designed to solve or tailor-fit many of our indexing problems. But to cover them all an article so that we could digest all of it is too overwhelming and will definitely need volumes of pages.

Rather, if it is what you're looking for, let me bring you to a reference that really helped me understand and kicked-off my dive-deep into Indexing in MarkLogic, and this is one of a very general guide for it -- [Inside MarkLogic Server](http://developer.marklogic.com/inside-marklogic).

By default, the moment Documents are ingested or created in a MarkLogic AppServer DB, it is automatically indexed as a Term List index or also known as the Universal Index. You may read on this in detail in [here](https://docs.marklogic.com/guide/concepts/indexing). When you're done with those, get back here, I'll try to cover how I've solved our required use-cases.

My fixation on MarkLogic's Indexing was borne by the fact that our topic is about the 2 key use-cases that can only be made to reality through indexing. Of all there are, only one specific type of indexing technique that can efficiently enable it, and what I'm referring to here is the Field Range Index. Feel free to correct me I'm wrong.

As somebody not too initiated with its utility at first, choosing and eventually using it was a mystery and cumbersome. 

Take the case of Auto-Suggest. It's most basic form almost naturally comes out of the box, or so I thought. From my shallow experience and reading all MarkLogic references, such as [ [developer's guide](developer.marklogic.com), [docs](https://docs.marklogic.com) ], specifically about the subject could have easily drowned me. But my patience and persistence paid-off. Here, the docs provides only, as expected the basics. 

Let's begin with baby-steps as well. From what I gathered, to get started, let's initialize a DB, calling it Samples. 

1. Ingest a document, with a URI: /content/george.xml which is to contain
```
<?xml  version="1.0" encoding="UTF-8"?>
<book>
...<bookTitle>All About George</bookTitle>
...<chapter1>
......<chapterTitle>Curious George</chapterTitle>
......<para>George Washington crossed the Delaware to see what was on the other side.</para>
...</chapter1>
</book>
```
2. Using the Query Console, we can warm it up by checking with fn:doc("/content/george.xml"). We should see the above content.
3. Now, let's do this quick auto-suggest test,
```
xquery version "1.0-ml";
import module namespace search =
 "http://marklogic.com/appservices/search"
 at "/MarkLogic/appservices/search/search.xqy";
search:suggest("*orge",<options xmlns="http://marklogic.com/appservices/search">
 <default-suggestion-source>
   <range type="xs:string" facet="true">
      <element ns="" name="para"/>
   </range>
 </default-suggestion-source>
</options>)
```
4. Click Run. But expect an error, that says about "para" not being range indexed!
5. In the Admin config at http://yourdomain:8001, go to the Databases/Samples/Element Range Indexes, add this index
![range-element-index](images/s02.png)
6. Go back to the Query Console and click Run again. You'll see the ff result:
```
" George Washington crossed the Delaware to see what was on the other side. "
```

Now that was easy right? But here's the rub and the more challenging part. We want to be able to specify that search:suggest will only lookup from elements [bookTitle and chapterTitle] and not from any other specific elements. How are we going to that? Deeper searches led me to "Field Range Index", which really resulted to something 'magical' as expected. 

The trick was to setup a default-suggestion-source constraint in options. To do that, modify the Query Console code in #3 above, to look like so,
```
xquery version "1.0-ml";
import module namespace search =
 "http://marklogic.com/appservices/search"
 at "/MarkLogic/appservices/search/search.xqy";
let $options := <options xmlns="http://marklogic.com/appservices/search">
<constraint name="suggestions">
    <range type="xs:string" collation="http://marklogic.com/collation/">
      <field name="any-field-name"/>
    </range>
  </constraint>
  <default-suggestion-source ref="suggestions" /></options>
search:suggest("*orge",$options)
```
Then in your Admin config, setup the ff:
1. Fields for "any-field-name"
2. Field Range Index

Still unconvinced? Let's progress applying what we've learned so far using the the built-in restful API for auto-suggest.

Here's the curl command line for invoking the rest-based API built-in auto-suggest.

curl --anyauth --user admin:admin -X GET -H "Accept: application/json" -i 'http://<your marklogic ip>:<your assigned port for your db>/v1/suggest?partial-q=*orge&options=opt-suggest'

For that curl command to work though, the options XML above may be stored in a file called opt-suggest.xml and load it via mlcp or curl put. 


[Prev:]()  <<------->> [Next:]()