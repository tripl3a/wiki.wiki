# Spark

## [Difference between repartition(1) and coalesce(1)](https://stackoverflow.com/questions/69148991/difference-between-repartition1-and-coalesce1)

`coalesce` has an issue where if you're calling it using a number smaller than your current number of executors, the number of executors used to process that step will be limited by the number you passed in to the coalesce function.

The `repartition` function avoids this issue by shuffling the data. In any scenario where you're reducing the data down to a single partition (or really, less than half your number of executors), you should almost always use `repartition` over coalesce because of this. The shuffle caused by repartition is a small price to pay compared to the single-threaded operation of a call to `coalesce(1)`

https://stackoverflow.com/a/71117612/10254742