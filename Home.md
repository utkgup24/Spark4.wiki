Welcome to the Spark4 wiki!
# Narrow vs Wide transformation
## Narrow transformation
In Narrow Transformation all the elements that required to compute the records in single partition live in single partition of parent RDD.eg map, filter, union 
Transformations with (usually) Narrow dependencies:
map
mapValues
flatMap
filter
mapPartitions
mapPartitionsWithIndex

## Wide transformation 
In wide transformation all the the elements that required to compute the record in single partition live in multiple partition of parent RDD . eg groupByKey, reduceBykey
Transformations with (usually) Wide dependencies: (might cause a shuffle)
cogroup
groupWith
join
leftOuterJoin
rightOuterJoin
groupByKey
reduceByKey
combineByKey
distinct
intersection
repartition
coalesce