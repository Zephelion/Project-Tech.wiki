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
<h2>Mongoose</h2>
<p align="center">
    <img src="images/mongoose.jpg">
</p>
<p>Mongoose is a MongoDB object modeling tool designed to work in an asynchronous environment. Mongoose supports both promises and callbacks.</p>
<h3>Defining models</h3>
<p>What makes mongoose so good is that it provides you an easy way to model your application through schemas.</p>

```
    const userSchema = new mongoose.Schema({

	firstname:{
		type:String,
		required:true,
	},
	lastname:{
		type:String,
		required:true
	},
	age:{
		type:String,
		required:true
	},
	email:{
		type:String,
		required:true
	},
	password:{
		type:String,
		required:true
	}
});
```
<p>I created a example user model in the above code. Models also have a few methods you can use to retrieve data</p>

```
User.find()
```

The above code is a simple way to get users from your database

<h3>Example 2</h3>
<p>Mongoose also gives you the freedom to filter on certain fields</p>

```
    const age = '21';

        User.find({age: age}, function(err,doc){
            console.log(doc);
	});
```
<p>The above example returns all user whose age are 21.</p>