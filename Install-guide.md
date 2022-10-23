**Watch this steps carefully ! Dragons ahead !**

_We are not responsable for enything that can appears pending the installation (data loss, break computer, burning house, WWIII, etc)_

***

## Requirements

### For binaries

**You will nead at least :**
* 4 Gigs of RAM
* 2 CPU cores at ~2.5GHz
* 30 Gigs of storage
* A working brain

**We recommends, for the best experience :**
* 8 Gigs of RAM
* 4 CPU cores at ~2.5GHz
* All storage you'll need for your personal documents and applications
* A fully working brain

### For compiling

**You will nead at least :**
* 8 Gigs of RAM
* 4 CPU cores at ~3GHz
* 150 Gigs of storage
* A working brain
* A lot of patience (compiling can take a while)

**We recommends, for the best experience :**
* 16 Gigs of RAM
* 6 CPU cores at ~3GHz
* 200-300 Gigs on SSD and more
* A fully working brain
* A lot of patience (compiling can take a while)

***

## Install script

We started to developp an install script. It is still in pre-alpha state, so don't use it. But if you wanna test it, and send us your return, we will be delighted.

***

## Setting up the disk

To install a Linux distro, you need to partition your disk with at least one partition to store the system. I recommend to use a large partition because Stock Linux is source based and the compilation of some packages can sometimes take more than 15 GB !
To partition your disk, I recommend to use the `cfdisk` utility because it's the TUI equivalent to `fdisk` and it's a little bit more intuitive than `fdisk`.

So, all you need to do is to create one partition for your system and, if you're on UEFI BIOS, a UEFI partition.
The UEFI partition needs to be formatted in some FAT filesystem.
Once you've created your partitions. You can format them. Use the `mkfs` utility to do that.
I recommend a FAT32 filesystem for the UEFI partition and an ext4 filesystem for the system partition.
Once all have been done, you can mount the system partition to `/mnt` with this command by replacing `/dev/xxx` with your device file:
```
mount /dev/xxx /mnt
```
After that, setup the LFS variable to /mnt with this command:
```
export LFS="/mnt"
```
**! Don't leave your terminal otherwise your LFS variable will be deleted and the next steps may break your host system !**

***

## Get the temporary system archive

To install Stock Linux, you need to download an LFS temporary system build to extract it in the LFS directory that you set up in the last page.
Go to the LFS directory:
```
cd $LFS
```

Download the archive:
```
wget http://stocklinux.hopto.org:8080/releases/lfs-temp-tools-r11.1-154-systemd+.tar.xz
```

Extract the archive and remove it:
```
tar -xpf lfs-temp-tools-r11.1-154-systemd+.tar.xz && rm lfs-temp-tools-r11.1-154-systemd+.tar.xz
```

**You're now ready to really install Stock Linux !** 🥳

***

## Installing the system

It's time to compile guys ! It can take a while, so grab a coffe and do some sport !

Firstly, you have to mount the filesystems in the LFS directory:
```
mount -v --bind /dev $LFS/dev
mount -v --bind /dev/pts $LFS/dev/pts
mount -vt proc proc $LFS/proc
mount --rbind /sys $LFS/sys
mount --make-rslave /sys $LFS/sys
mount -vt tmpfs tmpfs $LFS/run

if [ -h $LFS/dev/shm ]; then
  mkdir -pv $LFS/$(readlink $LFS/dev/shm)
fi
```

Now, let's chroot in our temporary system:
```
chroot "$LFS" /usr/bin/env -i   \
    HOME=/root                  \
    TERM="$TERM"                \
    PS1='(lfs chroot) \u:\w\$ ' \
    PATH=/usr/bin:/usr/sbin     \
    /bin/bash --login
```

Clean squirrel folders:
```
cd /var/squirrel/repos/local && rm * && touch INDEX && cd /
```

Get the installation file by writing some python code:
```
python3

import requests
r = request.get('http://stocklinux.hopto.org:8080/install.sh')
file = open('install.sh','wb')
file.write(r.content)
file.close
exit()
```

It's install time ! Simply sync the Stock Linux repos and install the entire system !
```
squirrel sync && squirrel get squirrel --quiet && bash install.sh
```

**Congratulations ! You've successfully installed Stock Linux ! All you need to do is to configure the distro to boot correctly now.**

***

## Configuring your system

Stock Linux is almost ready to boot. All you have to do is to compile the kernel, create the /etc files and configure GRUB.

To compile your kernel, just run this command:
```
squirrel get linux
```

Now it's time to create the needed /etc files:

* Install tzdata:

```
squirrel get tzdata
```

* Make a symlink from /usr/share/zoneinfo/XXXXX/City to /etc/localtime after installing tzdata using this command:
```
ln -s /usr/share/zoneinfo/XXXXX/City /etc/localtime
```

* Configure your keymap:
```
cat > /etc/vconsole.conf << "EOF"
KEYMAP=xx
FONT=Lat2-Terminus16
EOF
```

* Configure locales:
```
cat > /etc/locale.conf << "EOF"
LANG=<ll>_<CC>.<charmap><@modifiers>
EOF
```

* Configure input devices:
```
cat > /etc/inputrc << "EOF"

set horizontal-scroll-mode Off
set meta-flag On
set input-meta On
set convert-meta Off
set output-meta On
set bell-style none
"\eOd": backward-word
"\eOc": forward-word
"\e[1~": beginning-of-line
"\e[4~": end-of-line
"\e[5~": beginning-of-history
"\e[6~": end-of-history
"\e[3~": delete-char
"\e[2~": quoted-insert
"\eOH": beginning-of-line
"\eOF": end-of-line
"\e[H": beginning-of-line
"\e[F": end-of-line
EOF
```

* Configure the system:
```
cat > /etc/lsb-release << "EOF"
DISTRIB_ID="Stock Linux"
DISTRIB_RELEASE="rolling"
DISTRIB_CODENAME="stocklinux"
DISTRIB_DESCRIPTION="Stock Linux: The Real Power-User Experience"
EOF

cat > /etc/os-release << "EOF"
NAME="Stock Linux"
VERSION="rolling"
ID=stocklinux
PRETTY_NAME="Stock Linux rolling"
VERSION_CODENAME="rolling"
EOF
```

* Configure your hostname:
```
hostnamectl hostname [HOSTNAME]
```

* Configure the shells:
```
cat > /etc/shells << "EOF"
/bin/sh
/bin/bash
EOF
```

* Do not forget to start dbus at boot:
```
echo "export $(dbus-launch)" >> /etc/profile
```

* Get a dhcp client:
```
squirrel get dhcpcd
```

* Eventually get a wpa client:
```
squirrel get wpasupplicant
```

* Create the /etc/fstab file by following a good guide ^^

* Now configure GRUB:

* Mount your UEFI partition to /mnt if you're on UEFI

* Install the GRUB package:
```
squirrel get grub-efi
```

* Execute this command to install GRUB:
```
grub-install --target=x86_64-efi --efi-directory=/mnt
```

* You can generate an initramfs:
```
squirrel get dracut && dracut --kver=5.19.0
```

* Generate the grub.cfg file:
```
grub-mkconfig -o /boot/grub/grub.cfg
```

* Clean the distro by removing a static library:
```
rm /usr/lib/libbfd.a && rm /usr/lib/libbfd.la
```

* Create your user
```
useradd -m -G users,wheel,audio,video -s /bin/bash [USERNAME]
passwd [USERNAME]
```

**And that's it ! YOU CAN BOOT ON Stock Linux NOW !** 🥳
