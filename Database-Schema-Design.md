[https://www.mongodb.com/developer/products/mongodb/mongodb-schema-design-best-practices/](Best Practices)
1. Data that is accessed together should be stored together (but be mindful that documents have a 16MB max size)
2. While SQL categorizes one-to-one, one-to-many, many-to-many, MongoDB schema design should consider how "big" "many" actually is (because we can just embed data inside documents if "many" is actually "very few").
One-to-One - Prefer key value pairs within the document
One-to-Few - Prefer embedding
One-to-Many - Prefer embedding
One-to-Squillions - Prefer Referencing
Many-to-Many - Prefer Referencing
https://www.mongodb.com/developer/products/mongodb/schema-design-anti-pattern-massive-arrays/

https://www.mongodb.com/blog/post/6-rules-of-thumb-for-mongodb-schema-design
3. Why should we prefer _id? DB will always have an index for _id.