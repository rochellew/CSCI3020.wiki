# Study Materials 
## 1. ERD (Entity-Relationship Diagrams) and EERD (Enhanced Entity-Relationship Diagrams)

- ERD Symbols:
  * Entities: Rectangles
  * Attributes: Within the rectangles
  * Relationships: Diamond shapes
  * Cardinality: Crow's foot notation (One-to-Many, Many-to-Many)
  * Weak Entity: Double-lined rectangle
  * Composite Attribute: Attribute with sub-attributes

- EERD Additional Concepts:
  * Specialization and Generalization
  * Disjoint vs. Overlapping Specialization
  * Union (OR) relationships

Key Point: EERDs extend ERDs with more complex relationship types and hierarchies.

## 2. Database Normalization

- 1NF: Eliminate repeating groups, ensure atomic values
- 2NF: Be in 1NF and remove partial dependencies
- 3NF: Be in 2NF and remove transitive dependencies
- BCNF: A stricter form of 3NF
- 4NF: Deals with multi-valued dependencies
- 5NF: Addresses join dependencies

Key Point: Each normal form builds upon the previous one, addressing specific types of data redundancy.

## 3. SQL Server

- Basic Queries: SELECT, FROM, WHERE clauses
- JOINs: INNER, LEFT, RIGHT, FULL
- Subqueries: Can sometimes be replaced by JOINs
- Indexes: Improve read performance but can slow writes
- Cursors: For row-by-row processing (FORWARD-ONLY, STATIC, DYNAMIC)
- Triggers: AFTER, INSTEAD OF, DDL triggers
- Query Plan Caching: SQL Server reuses plans for performance

Key Point: Understanding performance implications of different SQL constructs is crucial.

## 4. ETL (Extract, Transform, Load)

- Extract: Reading data from source systems
- Transform: Cleaning, validating, and restructuring data
- Load: Writing processed data to the target system

Key Point: The Transform stage is crucial for ensuring data quality.

## 5. Data Warehousing

- Concepts: Facts, Dimensions, Star Schema, Snowflake Schema
- Components: Data Marts, Staging Area, OLAP Cubes, Metadata Repository
- Slowly Changing Dimensions: Track changes over time
- Conformed Dimensions: Shared across multiple fact tables or data marts

Key Point: Data warehouses are designed for efficient analysis and reporting.

## 6. NoSQL and MongoDB

- NoSQL Types: Document, Key-Value, Column-family, Graph
- CAP Theorem: Consistency, Availability, Partition Tolerance (pick two)
- MongoDB Concepts:
  * Collections and Documents
  * BSON format
  * Aggregation Pipeline

Key Point: NoSQL databases offer flexibility and scalability for certain use cases.

## 7. Integration with .NET

- MongoDB .NET Driver features:
  * Automatic BSON serialization/deserialization
  * Asynchronous operations support
  * LINQ query support

Key Point: The MongoDB .NET driver provides idiomatic ways to work with MongoDB in C#.

# General Study Tips:
1. Understand the relationships between concepts (e.g., how normalization affects database design).
2. Practice drawing ERDs and EERDs for sample scenarios.
3. Write and analyze SQL queries, especially those involving JOINs and subqueries.
4. Explore the trade-offs in different database designs and technologies.
5. For MongoDB, practice using the shell and a driver (like .NET) to perform CRUD operations and aggregations.