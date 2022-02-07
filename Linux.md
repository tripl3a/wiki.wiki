# Linux

## Collection of some commands

https://gist.github.com/tripl3a/d9051b8473fcc7a44f85642121a0c6ef

## Explain Shell Commands

https://explainshell.com/

## Filesystem

Change user/group ownership of files/directories:

```bash
chown {-R} <user>{:group} <file|directory>
# if you do not need to touch the user permissions and only need to set the group:
chgrp {-R} <group> <file|directory>
```

You can check what group a user belongs to with `groups <username>`.

## Linuxbrew

**Note: Casks can only be installed on MacOS systems!**

### Prerequisites (Ubuntu)

```bash
sudo apt-get install build-essential curl file git
```

### Installation (Ubuntu)

The installation script installs Homebrew to `/home/linuxbrew/.linuxbrew` using sudo if possible and in your home directory at `~/.linuxbrew` otherwise. Homebrew does not use sudo after installation. Using `/home/linuxbrew/.linuxbrew` allows the use of more binary packages (bottles) than installing in your personal home directory.

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

Add Homebrew to your PATH in `.bashrc`:

```bash
test -d ~/.linuxbrew && eval $(~/.linuxbrew/bin/brew shellenv)
test -d /home/linuxbrew/.linuxbrew && eval $(/home/linuxbrew/.linuxbrew/bin/brew shellenv)
echo "" >>~/.bashrc
echo "# Add Linuxbrew to PATH:" >>~/.bashrc
echo "eval \$($(brew --prefix)/bin/brew shellenv)" >>~/.bashrc
```

This will prevent analytics from ever being sent:

```
brew analytics off
```

## ZSH

Installing ZSH:

```
sudo apt install zsh
# or:
brew install zsh
```

[Set up zsh as default](https://github.com/ohmyzsh/ohmyzsh/wiki/Installing-ZSH#install-and-set-up-zsh-as-default). Note that this will not work if Zsh is not in your authorized shells list (`/etc/shells`) or if you don't have permission to use `chsh`. Alternatively, you can edit `/etc/passwd`, and change:
```
YOURUSERNAME:x:1000:1000:YOURUSERNAME,,,:/home/YOURUSERNAME:/bin/bash
```
to
```
YOURUSERNAME:x:1000:1000:YOURUSERNAME,,,:/home/YOURUSERNAME:/bin/zsh
```

Installing Oh-My-Zsh:

```
sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

Install [Powerline fonts](https://github.com/powerline/fonts)

https://linuxconfig.org/learn-the-basics-of-the-zsh-shell

Enable command auto-correction in `~/.zshrc`:

```
#Uncomment the following line to enable command auto-correction.
ENABLE_CORRECTION="true"
```

Install [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions/blob/master/INSTALL.md)

## SSH

## Debugging

```
ssh -v hostname
ssh -vv hostname
ssh -vvv hostname
```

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