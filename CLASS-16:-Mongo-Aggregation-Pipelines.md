# **Aggregation Pipeline Vocab List**
* **Aggregation Pipeline** - A framework for data aggregation modeled on the concept of data processing pipelines. Documents enter a multi-stage pipeline that transforms the documents into aggregated results
* **Pipeline Stages** - Transforms the documents as they pass through the pipeline.
* **Pipeline Expressions** - Specify the transformation to apply to the input documents. Expressions have a document structure and can contain other expression.
## **Pipeline Operators**
* **Aggregate** - Operates on a single collection, logically passing the entire collection into the aggregation pipeline
* **$match and $sort** - Takes advantage of an index when they occur at the beginning of the pipeline.
* **$geoNearn** - Takes advantage of a geospatial index. Must appear as the first stage in an aggregation pipeline.
* **$match | $limit | $skip** - Restricts the documents that enter at the beginning of the pipeline. When placed at the beginning of a pipeline, $match operations use suitable indexes to scan only the matching documents in a collection.
* **$sort** - Logically equivalent to a single query with a sort and can use an index. 