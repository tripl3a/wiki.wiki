# Kubernets

## Liveness Probe

```yaml
        livenessProbe:
          exec:
            command:
              - sh
              - -c
              - wget --no-proxy -t 1 -T 2 spark-master-svc:7077 2>&1 | grep -w connected.
          initialDelaySeconds: 5
          periodSeconds: 5
          timeoutSeconds: 3
          failureThreshold: 3
```

```bash
$ wget --no-proxy -t 1 -T 2 spark-master-svc:7077
--2020-12-03 17:05:07--  http://spark-master-svc:7077/
Resolving spark-master-svc... 10.254.51.34
Connecting to spark-master-svc|10.254.51.34|:7077... connected.
HTTP request sent, awaiting response... Read error (Operation timed out) in headers.
Giving up.
```