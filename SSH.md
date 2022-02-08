# SSH

## Debugging

```
ssh -v hostname
ssh -vv hostname
ssh -vvv hostname
```

## Local port forwarding

```
# general syntax
ssh -L local_port:localhost_ip:remote_port ssh_server_hostname
# concrete example
ssh –L 5901:127.0.0.1:4492 pnap@ssh.server.com
```

## Allow remote access via SSH on Linux server

Check if you have the `authorized_keys` file under `~/.ssh` directory. If not:

```bash
cd ~/.ssh  
touch authorized_keys 
```

`authorized_keys` is the default file name defined by OpenSSH used to store the public keys. You can maintain multiple public keys in this file. Make sure that each key is on a single line and no line-breaks in the middle of the key.

## Add your remote server information 

Add your remote server information in configuration file `~/.ssh/config` in below format:

```
Host <hostname>
  HostName <hostname>
  User <username>
  IdentityFile C:\Users\<username>\.ssh\id_rsa
```

In case you have multiple servers to connect, just keep the format and append them one by one.