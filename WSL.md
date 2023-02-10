# Setup WSL and Docker

## WSL

https://learn.microsoft.com/en-us/windows/wsl/setup/environment

wsl --install Ubuntu

Set up your Linux username and password

sudo apt update && sudo apt upgrade

Set up Windows Terminal

Set up Visual Studio Code
* https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-containers
* WSL Extension
* Dev Containers Extension
* Docker Extension

## Install Docker in WSL 2 without Docker Desktop

### Rootles

https://thenewstack.io/how-to-run-docker-in-rootless-mode/?utm_source  

Funktioniert nicht in WSL! (https://github.com/microsoft/WSL/issues/7466)

### Mit Root

also so: https://nickjanetakis.com/blog/install-docker-in-wsl-2-without-docker-desktop?utm_source