* To find a file in the HDFS: `hdfs dfs -ls -R / | grep [search_term]`
* copy local folder to HDFS: `hdfs dfs -put /path/in/linux /hdfs/path`
* copy file from HDFS to local: `hdfs dfs -get /hdfs/source/path /localfs/destination/path`
* Check total size of Hive table: 
  * HDFS Cmd
    * `hdfs dfs -du -s -h hdfs://path/to/table`
    * By partition: `hdfs dfs -du -h hdfs://path/to/table`
    * Output columns are: `size`, `disk space consumed with all replicas`, `full_path`
  * [SQL way](https://www.legendu.net/misc/blog/get-size-of-tables-on-hdfs/#The-SQL-Query-Way)

## Check Workflow Logs

```bash
export OOZIE_URL=http://host:11000/oozie
oozie jobs
oozie job -info 0000000-230109183554472-oozie-oozi-W
oozie job -log 0000000-230109183554472-oozie-oozi-W | grep -iE 'exception|error'

yarn application -list -appStates ALL
yarn logs -applicationId application_1673289140254_0859 | grep -iE "exception|error"
yarn logs -applicationId application_1673289140254_0880 | grep -B 2 -A 2 -iE "exception|error"
```

## Accessing Hadoop configuration from PySpark

```python
spark = SparkSession.builder.getOrCreate()
hadoop_config = spark._jsc.hadoopConfiguration()
```
https://donagh.io/2020/04/08/accessing-hadoop-configuration-from-pyspark.html