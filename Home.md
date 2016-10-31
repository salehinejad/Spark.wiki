Welcome to the Spark wiki!
#Installation

#Resilient Distributed Datasets (RDDs)

#Configuration

#Spark functions
## Transformation
filter()

## Action
count()

saveAsTextFile('path'): to save (dump) the RDD file to a path. It automatically dumps in separate files, but we can converge all into one using the repartition(n) command where n is number of partitions:
res.repartition(1).saveAsTextFile('MyPath')
repartition is a transformation command.