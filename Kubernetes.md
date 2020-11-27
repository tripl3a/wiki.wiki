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