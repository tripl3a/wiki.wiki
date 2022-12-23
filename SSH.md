# SSH

* [Reverse SSH Port Forwarding](https://blog.devolutions.net/2017/03/what-is-reverse-ssh-port-forwarding/)

## Probleme mit SSH Keys

```bash
mkdir ~/.ssh
chmod 700 ~/.ssh
touch ~/.ssh/authorized_keys
chmod 644 ~/.ssh/authorized_keys
touch ~/.ssh/known_hosts
chmod 644 ~/.ssh/known_hosts
touch ~/.ssh/config
chmod 644 ~/.ssh/config
touch ~/.ssh/id_rsa
chmod 600 ~/.ssh/id_rsa
touch ~/.ssh/id_rsa.pub
chmod 644 ~/.ssh/id_rsa.pub
```

Für alle weiteren Schlüsselpaare gilt die gleiche Berechtigungsverteilung wie bei id_rsa/id_rsa.pub.

## SCP

### Usage

```
scp <options> source_path destination_path
```

### Commands

* Copy file to remote: `scp file user@host:/path/to/file`
* Copy file from remote `scp user@host:/path/to/file /local/path/to/file`
* Copy multiple files: `scp file1 file2 user@host:/path/to/directory/`
* Copy entire directory: `scp -r /path/to/directory user@host:/path/to/parent-directory/` 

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

### Resume scp with partially copied files

By using `rsync` over `ssh`:

```bash
rsync -Pz -e ssh host:/remote/path /local/path
```

The key option is `-P`, which is the same as `--partial --progress`.  
Other options can also be used, such as `-z` (to enable compression).  
The manual: https://download.samba.org/pub/rsync/rsync.html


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