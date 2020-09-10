# Linux

## Linuxbrew

### Prerequisites (Debian or Ubuntu)

```bash
sudo apt-get install build-essential curl file git
```

### Installation

The installation script installs Homebrew to `/home/linuxbrew/.linuxbrew` using sudo if possible and in your home directory at `~/.linuxbrew` otherwise. Homebrew does not use sudo after installation. Using `/home/linuxbrew/.linuxbrew` allows the use of more binary packages (bottles) than installing in your personal home directory.

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

Follow the Next steps instructions to add Homebrew to your PATH and to your bash shell profile script, either `~/.profile` on Debian/Ubuntu or `~/.bash_profile` on CentOS/Fedora/Red Hat.


```bash
test -d ~/.linuxbrew && eval $(~/.linuxbrew/bin/brew shellenv)
test -d /home/linuxbrew/.linuxbrew && eval $(/home/linuxbrew/.linuxbrew/bin/brew shellenv)
test -r ~/.bash_profile && echo "eval \$($(brew --prefix)/bin/brew shellenv)" >>~/.bash_profile
echo "eval \$($(brew --prefix)/bin/brew shellenv)" >>~/.profile
```

This will prevent analytics from ever being sent:

```
brew analytics off
```

## SSH

### Allow remote access via SSH on Linux server

Check if you have the `authorized_keys` file under `~/.ssh` directory. If not:

```bash
cd ~/.ssh  
touch authorized_keys 
```

`authorized_keys` is the default file name defined by OpenSSH used to store the public keys. You can maintain multiple public keys in this file. Make sure that each key is on a single line and no line-breaks in the middle of the key.

### Add your remote server information 

Add your remote server information in configuration file `~/.ssh/config` in below format:

```
Host <hostname>
  HostName <hostname>
  User <username>
  IdentityFile C:\Users\<username>\.ssh\id_rsa
```

In case you have multiple servers to connect, just keep the format and append them one by one.