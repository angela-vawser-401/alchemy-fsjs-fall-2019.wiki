# **NoSQL Data Modeling Technique Cheat Sheet**
### Conceptual Techniques
* **Denormalization** - The copying of the same data into multiple documents or tables in order to simplify/optimize query processing or to fit the user’s data into a particular data model.
* **Aggregates** - Soft schema allows one to use a single Aggregate (product) that can model all types of products and their attributes.
* **Application Side Joins** - An application that handles joins by using Denormalization and Aggregates (embedding nested entities).
### General Modeling Techniques
* **Atomic Aggregates** - Allows one to store a single business entity as one document, row or key-value pair and update it atomically.
* **Enumerable Keys** - Unordered Key-Value data model entries can be partitioned across multiple servers by hashing the key.
* **Dimensionality Reduction** - Allows one to map multidimensional data to a Key-Value model or to other non-multidimensional models.
* **Index Table** - Allows one to take advantage of indexes in stores that do not support indexes internally.
* **Composite Key Index** - Allows one to build a multidimensional index which is fundamentally similar to the previously described Dimensionality Reduction technique.
* **Aggregation with Composite Keys** - May be used for different types of grouping to keep collocated, make possible to fetch into memory and eliminate site duplicates.
* **Inverted Search** – Direct Aggregation - A data processing pattern that uses an index to find data that meets a criteria, but aggregates data using original representation or full scans.
### Hierarchy Modeling Techniques
* **Tree Aggregation** - Graphs modeled as a single record or document.
* **Adjacency Lists** - A straightforward way of graph modeling where each node is modeled as an independent record that contains arrays of direct ancestors or descendants.
* **Materialized Paths** - Helps to avoid recursive traversals of tree-like structures by attributing each node by identifiers of all its parents or children, so that it is possible to determine all descendants or predecessors of the node without traversal.
* **Nested Sets** - A standard technique for modeling tree-like structures; stores the leafs of the tree in an array and maps each non-leaf node to a range of leafs using start and end indexes.
* **Nested Documents Flattening: Numbered Field Names** - Indexes each skill and corresponding level as a dedicated pair of fields, and searches for all pairs simultaneously. 
* **Nested Documents Flattening: Proximity Queries** - Uses proximity queries that limit the acceptable distance between words in the document.
* **Batch Graph Processing** - Makes Key-Value stores, Document databases, and BigTable-style databases suitable for processing large graphs