By [Edison Macabebe](edmacabebe@gmail.com) || [look me up in my linkedin](https://www.linkedin.com/in/edison-macabebe-31709b35/)

One of the pains of many developers is figuring out how or what best to represent schema's for each domain. A Domain's data schematic do definitely differ substantially when compared to another. By domain, the standard thought process is, that it is synonymous to an industry. A domain schema for the Legal industry may differ from that of the Academe, Healthcare, or that from Manufacturing, or more so, from a Financial industry standpoint.

What property or column or element that is a key or a set of crucial keys for searching from a jungle of tables or documents is a 'pain in the neck" for uniformity in order to a achieve speedy design resolution when developers like ourselves are assigned to a new project focused on solving the automation problem of the focused domain.

However, alas, there exist, especially for document-based databases, a schema pattern for containing industry-specific content that meets the "as is" and "as used" [high-performant data-model ideals](https://developer.marklogic.com/learn/data-modeling).

Calling on the [Envelop Pattern](https://github.com/marklogic-community/marklogic-data-hub/wiki/Envelope-Pattern) to get up on the stage please.

Makes sense? But here's our innovation. Although, I'm aware of the merits of designing/writing our data model schema as XML, our omnicient yet parochial/dogmatic technology leaders are adverse to using it, unfortunately. In spite of it, they also wait for us to spoon feed them of what would be the better design. So we quietly came up with our own JSON version of the EP.

```javascript
document : {
..header : {},
..content: {},
..metadata: {
....triples: [],
....friends: []
..}
}
```

The header property, may now be conveniently used to contain properties that speeds-up our eventual search functionalities, using its properties as key indeces. For example,

```javascript
header : {
..names : {
....firstName: "",
....lastName: "",
....middleName: "",
....fullName: ""
..},
..identity: ""
..},
..address: ""
}
``` 

While the content property is obviously used solely for the purpose of containing domain specific properties that will address your app's requirements.

Finally, the metadata, as its name implies, is intended to contain extra data about this document, such as semantics, relationships and what have you.











[Prev:Welcome to our MarkLogic, AngularJs Nodejs on Redhat's Openshift Origin Kubernetes CICD Project](https://github.com/edmacabebe/d3v3nvy/wiki/Welcome-to-our-MarkLogic,-AngularJs-Nodejs-on-Redhat's-Openshift-Origin-Kubernetes-CICD-Project)  <<------->> [Next:Bootstrapping and Database Initialization](https://github.com/edmacabebe/d3v3nvy/wiki/Bootstrapping-and-Database-Initialization)