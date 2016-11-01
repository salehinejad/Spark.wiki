Welcome to the Spark wiki!
#Installation

#Resilient Distributed Datasets (RDDs)
There are two ways to create RDDs: 

1) parallelizing an existing collection in your driver program.

2) referencing a dataset in an external storage system, such as a shared filesystem, HDFS, HBase, or any data source offering a Hadoop InputFormat.

#Configuration

#Spark functions
## Transformation
filter()

map(func): Return a new distributed dataset formed by passing each element of the source through a function func.

## Action
count()

reduce(func): Aggregate the elements of the dataset using a function func; _takes two returns one_

saveAsTextFile('path'): to save (dump) the RDD file to a path. It automatically dumps in separate files, but we can converge all into one using the repartition(n) command where n is number of partitions:
res.repartition(1).saveAsTextFile('MyPath')
repartition is a transformation command.