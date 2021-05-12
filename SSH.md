Local port forward:

```
# general syntax
ssh -L local_port:destination_server_ip:remote_port ssh_server_hostname
# concrete example:
ssh –L 5901:188.17.0.5:4492 pnap@ssh.server.com
```