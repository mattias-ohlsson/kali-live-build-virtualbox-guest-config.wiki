# Download

* kali-linux-20150212-virtualbox-vm-amd64

* * [magnet:?xt=urn:btih:4b3b024f4d54c239cb1c816deaa82b5d954c14fb&dn=kali-linux-20150212-virtualbox-vm-amd64&tr=udp%3A%2F%2Ftracker.publicbt.com%3A80](magnet:?xt=urn:btih:4b3b024f4d54c239cb1c816deaa82b5d954c14fb&dn=kali-linux-20150212-virtualbox-vm-amd64&tr=udp%3A%2F%2Ftracker.publicbt.com%3A80)

* kali-linux-20150212-virtualbox-vm-se-amd64

* * [magnet:?xt=urn:btih:343810f54186c8881da432904236a4094f395c38&dn=kali-linux-20150212-virtualbox-vm-se-amd64&tr=udp%3A%2F%2Ftracker.publicbt.com%3A80](magnet:?xt=urn:btih:343810f54186c8881da432904236a4094f395c38&dn=kali-linux-20150212-virtualbox-vm-se-amd64&tr=udp%3A%2F%2Ftracker.publicbt.com%3A80)

* kali-linux-20150120-virtualbox-vm-se-amd64

* * [magnet:?xt=urn:btih:54bb6b4fda09f03e0154405ea218367a71e12950&dn=kali-linux-20150120-virtualbox-vm-se-amd64&tr=udp%3A%2F%2Ftracker.publicbt.com%3A80](magnet:?xt=urn:btih:54bb6b4fda09f03e0154405ea218367a71e12950&dn=kali-linux-20150120-virtualbox-vm-se-amd64&tr=udp%3A%2F%2Ftracker.publicbt.com%3A80)

# Naming

Default:

> kali-linux-DATE-virtualbox-vm-amd64.iso

    kali-linux-20140830-virtualbox-vm-amd64.iso

Keyboard layout (keyboard-layouts=se):

>kali-linux-DATE-virtualbox-vm-se-amd64.iso

Kali-iso (www.kali.org/downloads/):

> kali-linux-1.0.6-amd64.iso

Kali-vm (www.offensive-security.com/kali-llnux-vmware-arm-image-download/):

> kali-linux-1.0.6-vm-amd64.7z

# No eject (Kali < 1.1)

    root@kali:~# tail /lib/live/boot-init.sh
    # Check if we need to eject the drive
    if grep -qs "cdrom-detect/eject=false" /proc/cmdline || \
       grep -qs "noeject" /proc/cmdline || \
       grep -qs "find_iso" /proc/cmdline
    then
        return
    else
        Eject
    fi

Add noeject (auto/config):

> --bootappend-live "boot=live noeject noconfig=sudo username=root hostname=kali" \

# Torrent release

    KEYB=$(sed -n 's|.*keyboard-layouts=\([a-z]*\).*|\1-|p' auto/config)
    NAME="kali-linux-$(date +%Y%m%d)-virtualbox-vm-${KEYB}amd64"
    mkdir $NAME
    mv *.iso $NAME/$NAME.iso
    (cd $NAME ; sha1sum *.iso > $NAME.txt.sha1sum)
    mktorrent -a 'udp://tracker.publicbt.com:80' --comment="$NAME" $NAME/

# Git

## Upstream

> git://git.kali.org/live-build-config.git

# Notes

## Error VERR_FILE_NOT_FOUND

    root@kali:~# service virtualbox-guest-utils start
    [....] Starting VirtualBox AdditionsVBoxService: error: VbglR3Init failed with rc=VERR_FILE_NOT_FOUND
     failed!

    root@kali:~# /usr/sbin/VBoxService
    VBoxService: error: VbglR3Init failed with rc=VERR_FILE_NOT_FOUND

    root@kali:~# strace /usr/sbin/VBoxService 2>&1 | grep -e "ENOENT" -e "write("
    access("/etc/ld.so.nohwcap", F_OK)      = -1 ENOENT (No such file or directory)
    access("/etc/ld.so.preload", R_OK)      = -1 ENOENT (No such file or directory)
    access("/etc/ld.so.nohwcap", F_OK)      = -1 ENOENT (No such file or directory)
    access("/etc/ld.so.nohwcap", F_OK)      = -1 ENOENT (No such file or directory)
    access("/etc/ld.so.nohwcap", F_OK)      = -1 ENOENT (No such file or directory)
    access("/etc/ld.so.nohwcap", F_OK)      = -1 ENOENT (No such file or directory)
    open("/usr/lib/locale/locale-archive", O_RDONLY) = -1 ENOENT (No such file or directory)
    open("/usr/lib/locale/en_US.UTF-8/LC_CTYPE", O_RDONLY) = -1 ENOENT (No such file or directory)
    open("/dev/vboxguest", O_RDWR|O_CLOEXEC) = -1 ENOENT (No such file or directory)
    write(2, "VBoxService", 11VBoxService)             = 11
    write(2, ": ", 2: )                       = 2
    write(2, "error: ", 7error: )                  = 7
    write(2, "VbglR3Init failed with rc=VERR_F"..., 45VbglR3Init failed with rc=VERR_FILE_NOT_FOUND) = 45
    write(2, "\n", 1

    root@kali:~# /usr/lib/dkms/dkms_autoinstaller start
    [....] dkms: running auto installation service for kernel 3.12-kali1-amd64:
    Kernel preparation unnecessary for this kernel.  Skipping...
    
    Building module:
    cleaning build area....
    make KERNELRELEASE=3.12-kali1-amd64 -C /lib/modules/3.12-kali1-amd64/build M=/var/lib/dkms/virtualbox-guest/4.1.18/build....(bad exit status: 2)
    Error! Bad return status for module build on kernel: 3.12-kali1-amd64 (x86_64)
    Consult /var/lib/dkms/virtualbox-guest/4.1.18/build/make.log for more information.
    . ok

    root@kali:~# cat /var/lib/dkms/virtualbox-guest/4.1.18/build/make.log
    DKMS make.log for virtualbox-guest-4.1.18 for kernel 3.12-kali1-amd64 (x86_64)
    lör  5 apr 2014 10:44:06 UTC
    make: Entering directory `/usr/src/linux-headers-3.12-kali1-amd64'
      LD      /var/lib/dkms/virtualbox-guest/4.1.18/build/built-in.o
      LD      /var/lib/dkms/virtualbox-guest/4.1.18/build/vboxguest/built-in.o
      CC [M]  /var/lib/dkms/virtualbox-guest/4.1.18/build/vboxguest/VBoxGuest-linux.o
    /var/lib/dkms/virtualbox-guest/4.1.18/build/vboxguest/VBoxGuest-linux.c:206:49: error: expected ‘=’, ‘,’, ‘;’, ‘asm’ or ‘__attribute__’ before ‘g_VBoxGuestPciId’
    /var/lib/dkms/virtualbox-guest/4.1.18/build/vboxguest/VBoxGuest-linux.c:216:1: error: ‘__mod_pci_device_table’ aliased to undefined symbol ‘g_VBoxGuestPciId’
    make[4]: *** [/var/lib/dkms/virtualbox-guest/4.1.18/build/vboxguest/VBoxGuest-linux.o] Error 1
    make[3]: *** [/var/lib/dkms/virtualbox-guest/4.1.18/build/vboxguest] Error 2
    make[2]: *** [_module_/var/lib/dkms/virtualbox-guest/4.1.18/build] Error 2
    make[1]: *** [sub-make] Error 2
    make: *** [all] Error 2
    make: Leaving directory `/usr/src/linux-headers-3.12-kali1-amd64'

### Fix: Use virtualbox from backports

config/package-lists/virtualbox.list.chroot:

    virtualbox-guest-x11

virtualbox 4.3 from backports: 

> http.kali.org/kali/dists/debian-wheezy-backports/contrib/binary-amd64/Packages

    echo "deb http://http.kali.org/kali debian-wheezy-backports contrib" > config/archives/debian-wheezy-backports.list.chroot

config/archives/debian-wheezy-backports.pref.chroot: 

    Package: virtualbox-guest-*
    Pin: release n=debian-wheezy-backports
    Pin-Priority: 600
    
    Package: *
    Pin: release n=debian-wheezy-backports
    Pin-Priority: -1