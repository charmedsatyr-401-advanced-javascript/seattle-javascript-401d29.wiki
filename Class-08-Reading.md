### SQL vs. NoSQL
* SQL databases are relational and table-based, while NoSQL databases are document based  and rely on key-value pairs and other collections that don't have standard schema definitions.
* SQL databases use Structured Query Language (SQL). NoSQL uses queries focused on collections of documents; Unstructured Query Language (UnQL) varies from database to database.
* SQL databases may not handle hierarchical data storage well, but NoSQL does. NoSQL is preferred for large data sets.
* SQL loads can be managed by increasing the performance of a single server, while NoSQL loads are best managed by distributing the database infrastructure over multiple servers.
* SQL is more stable and better for data integrity. NoSQL is less stable for high load and complex transactional applications.
* SQL databases include MySql, Oracle, and Postgres. NoSQL databases include MongoDB, Redis, and CouchDb.

### MongoDB
MongoDB is one of the most popular NoSQL databases and stores data in JSON-like documents. It is a non-relational database. It is fast, horizontally scalable, manageable, and uses dynamic schema.

### NoSQL Data Modeling Techniques
* SQL databses were designed to work with the end user, who often requires in-database aggregation and integrity-checking. Relational modeling is typically driven by the structure of available data. The main design theme is  “What answers do I have?”
* Applications might not need these things, so NoSQL data modeling often starts from application-specific queries. NoSQL data modeling is typically driven by application-specific access patterns, i.e. the types of queries to be supported. The main design theme is “What questions do I have?”
* Relational databases are not very convenient for hierarchical or graph-like data modeling and processing. Graph databases are obviously a perfect solution for this area, but actually most of NoSQL solutions are surprisingly strong for such problems.
* NoSQL data modeling conceptual techniques include: (1) Denormalization, (2) Aggregates, (3) Application Side Joins, (4) Atomic Aggregates, (5) Enumerable Keys, (6) Dimensionality Reduction, (7) Index Table, (8) Composite Key Index, (9) Aggregation with Composite Keys, (10) Inverted Search – Direct Aggregation, (11) Tree Aggregation,  (12) Adjacency Lists, (13) Materialized Paths, (14) Nested Sets, (15) Nested Documents Flattening: Numbered Field Names, (16) Nested Documents Flattening: Proximity Queries, and (17) Batch Graph Processing.