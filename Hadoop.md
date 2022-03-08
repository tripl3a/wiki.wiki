* To find a file in the HDFS: `hdfs dfs -ls -R / | grep [search_term]`
* Check total size of Hive table: 
  * HDFS Cmd
    *`hdfs dfs -du -s -h hdfs://path/to/table`
    * By partition: `hdfs dfs -du -h hdfs://path/to/table`
    * Output columns are: `size`, `disk space consumed with all replicas`, `full_path`
  * [SQL way](https://www.legendu.net/misc/blog/get-size-of-tables-on-hdfs/#The-SQL-Query-Way)