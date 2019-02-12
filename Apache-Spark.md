# RDD
RDD(a.k.a Resilient Distributed Datasets) is a distributed memory abstraction that allows program do in-memory calculation of large dataset.  Different from DMS(Distributed Memory System),  RDD is read-only and can only be calculated from other data source or parent RDDs. 

Comparing with DMS, RDD keeps linear track information of how RDD is generated and is much simplier for fault tolerant and failure recovery. RDD also provides a graceful de-grade when memory is not available with performance equals to normal workflow systems.

Above RDD characteristics makes it very easy to develop fast in-memory data processing applications.  Spark streaming, machine learning library, Spark SQL, GraphX are all built upon RDD. RDD provides an abstact interface to applications and make it possible to run applications on customized RDD etc HDFS RDD, File System RDD, IgniteRDD (which is the distributed in-memory with index enabled RDD implementation).

As RDD has to be derived from parent dependencies and is read only, it is not designed or optimized for ad-hoc random memory calculation applications. 

_**RDD is a very good example of trade-off feature but optimized for a subset of problems.**_

# Spark SQL
## Catalyst Framework
## DataFrame & DataSet

# References
[1] https://spark.apache.org/research.html

[2] Resilient Distributed Datasets: A Fault-Tolerant Abstraction for In-Memory Cluster Computing

[3] https://ignite.apache.org/use-cases/spark/shared-memory-layer.html