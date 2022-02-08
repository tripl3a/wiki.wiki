# SSH

## SCP

### Usage

```
scp <options> source_path destination_path
```

### Commands
| Task  | Command  |
|---|---|
|  Download a remote folder  |  `scp -r ec2-user@<ssh-host>:/home/letsencrypt-20180825 ./`  |
|  Upload a file  |  `scp -i <ssh-keyfile> /tmp/hosts ec2-user@<ssh-host>:/root/`  |
|  Upload a folder  | `scp -r /tmp/abc/ ec2-user@<ssh-host>:/root/`  |
|  Upload with timestamps/permissions kept  |  `scp -rp /tmp/abc/ ec2-user@<ssh-host>:/root/`  |
|  Mount remote directory as local folder  | `sshfs name@server:/path/remote_folder /path/local_folder` |

```
scp file user@host:/path/to/file                        # copying a file to the remote system using scp command
scp user@host:/path/to/file /local/path/to/file         # copying a file from the remote system using scp command

scp file1 file2 user@host:/path/to/directory            # copying multiple files using scp command
scp -r /path/to/directory user@host:/path/to/directory  # Copying an entire directory with scp command
```
### Conditions

```
-r      # transfer directory 
-v      # see the transfer details
-C      # copy files with compression
-l 800  # limit bandwith with 800
-p      # preserving the original attributes of the copied files
-P      # connection port
-q      # hidden the output
```

Source: https://devhints.io/scp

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