#ORM/Modeling

From wikipedia:
>Object-relational mapping (ORM, O/RM, and O/R mapping tool) in computer science is a programming technique for converting data between incompatible type systems using object-oriented programming languages. This creates, in effect, a "virtual object database" that can be used from within the programming language.

Basically, we store our data as a model (in a specific form) in a document database (Mongo DB), and we can use pre-defined queries to access that data. The data is stored with it's fields as part of the structure of the database, so that we can look up information based on the key-value pairs inside the obect, rather than a relational DB like Postregres that requires SQL and splitting the data into columns to access.

In Mongoose, we can use middleware to `pre` and `post` **hook** into the process to do something before or after the operation on that data is completed.  

Here is an example of doing more than 1 operation prior to a save operation using async/await:
```js

schema.pre('save', async function() {
  await doStuff();
  await doMoreStuff();
});
```

Pretty powerful!
