<p>Getting data from somewhere is important for every application. For this project I will be using MongoDB in combination of mongoose to make sure everything runs smoothly</p>

<h2>MongoDB</h2>
<p align="center">
    <img src="images/mongodb.png">
</p>
<p>MongoDB is a document-oriented NoSQL database used for high volume data storage. Instead of using tables and rows as in the traditional relational databases, MongoDB makes use of collections and documents. Documents consist of key-value pairs which are the basic unit of data in MongoDB. Collections contain sets of documents and function which is the equivalent of relational database tables. MongoDB is a database which came into light around the mid-2000s.</p>

<h3>Features</h3>
<ul>
    <li>Each database contains collections which in turn contains documents. Each document can be different with a varying number of fields. The size and content of each document can be different from each other.</li>
    <li>The document structure is more in line with how developers construct their classes and objects in their respective programming languages. Developers will often say that their classes are not rows and columns but have a clear structure with key-value pairs.</li>
    <li>The rows (or documents as called in MongoDB) doesn’t need to have a schema defined beforehand. Instead, the fields can be created on the fly.</li>
    <li>The data model available within MongoDB allows you to represent hierarchical relationships, to store arrays, and other more complex structures more easily.</li>
</ul>
<p>Collection – This is a grouping of MongoDB documents. A collection is the equivalent of a table which is created in any other RDMS such as Oracle or MS SQL. A collection exists within a single database. As seen from the introduction collections don’t enforce any sort of structure.</p>
<strong>Example collection</strong>
<p align="center">
    <img src="images/collection.png">
</p>
