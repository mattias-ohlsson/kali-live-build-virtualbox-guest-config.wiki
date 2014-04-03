# Debian

Packages from silent preseed install: 

    root@debian:~# dpkg --get-selections | grep virtualbox
    virtualbox                  install 
    virtualbox-dkms             install 
    virtualbox-guest-dkms       install 
    virtualbox-guest-utils      install 
    virtualbox-guest-x11        install 
    virtualbox-ose-guest-x11    install 
    virtualbox-qt               install