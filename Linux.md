# Linux

## SSH

### Allow remote access via SSH

Check if you have the `authorized_keys` file under `~/.ssh` directory. If not:

```bash
cd ~/.ssh  
touch authorized_keys 
```

`authorized_keys` is the default file name defined by OpenSSH used to store the public keys. You can maintain multiple public keys in this file. Make sure that each key is on a single line and no line-breaks in the middle of the key.