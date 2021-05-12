Local port forward:

```
# general syntax
ssh -L local_port:localhost_ip:remote_port ssh_server_hostname
# concrete example
ssh –L 5901:127.0.0.1:4492 pnap@ssh.server.com
```