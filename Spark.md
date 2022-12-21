# Spark

## Grep Worker Logs

TODO: adjust for spark instead of storm

```
for h in host1 host2 host3; do echo "connect $h" && ssh $h 'find ~/apache-storm/logs/workers-artifacts/topology-2-1671029153/* -name worker.log.* -print -exec zgrep -E "error|exception" {} \; > /tmp/grep_log.log' && scp $h:/tmp/grep_log.log /tmp/grep_log_$h.log; done && cat /tmp/grep_log_*.log | sort > storm_errors.log
```

## Difference between repartition(1) and coalesce(1)

`coalesce` has an issue where if you're calling it using **a number smaller than your current number of executors**, the number of executors used to process that step will be limited by the number you passed in to the coalesce function.

The `repartition` function avoids this issue by shuffling the data. **In any scenario where you're reducing the data down to a single partition (or really, less than half your number of executors), you should almost always use `repartition` over coalesce because of this.** The shuffle caused by repartition is a small price to pay compared to the single-threaded operation of a call to `coalesce(1)`

https://stackoverflow.com/a/71117612/10254742