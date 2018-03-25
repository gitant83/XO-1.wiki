# Install Debian on a SD-Card

This howto is based on the official [Debian Jessie on XO](http://wiki.laptop.org/go/Debian_Jessie_on_XO) tutorial. It basically follows the same guidelines as the original. Additional parts are taken from [Kernel - OLPC](http://wiki.laptop.org/go/Kernel#Building_a_kernel_RPM) and [8.6. Compiling a New Kernel](https://www.debian.org/releases/jessie/i386/ch08s06.html.en)

## Requirements

* Your SD-Card should be large enough to hold all of your desired data. (It should be possible to squeeze down your minimal Debian installation to ~120MB - however this may affect your user experience)
* Some sort of GNU/Linux to run these commands on (preferably [Debian](http://www.debian.org) or one of its derivatives)
* Your personal [developer key](http://wiki.laptop.org/go/Activation_and_developer_keys) (if you want to boot any unsigned software on a real _XO-1_)
* Preferably a [recent](http://wiki.laptop.org/go/OLPC_Firmware_q2f20) firmware on your _XO-1_ (http://wiki.laptop.org/go/Firmware#XO-1)

## Installation

I just assume that you are working on a _i386_ and have _root_ access while following this guide, because it simplifies the whole process. The following steps include installing additional software, downloading packages and mounting folders. At least the '_mounting part_' needed some leveraged privileges on my system - so be aware!

You have to decide where to store or work on your file system. There are multiple options to do that:

* You could simply create a dedicated folder on your hard-drive and copy the content of this folder onto your SD-Card. **(which is probably the _easiest way_ to do it)**

* You could mount the SD-Card directly in your OS and work on the card itself. **(which is probably the _slowest way_ to do it)**

* You could use _dd_ to create a template image and resize the rootfs after deployment. **(which is probably the _most advanced way_ to do it)**

* You could do it directly on your _XO-1_ **(which is probably the _worst way_ to do it)**

Once you have considered all of these facts and you are ready to turn your old and forgotten _XO-1_ into something incredibly awesome, it is time to...

* ...prepare your build system...

`mkdir olpc`

`apt-get install debootstrap binutils git fakeroot...`

* ...and get your minimal Debian base image (choose the mirror that is closest to you)

`debootstrap --arch i386 jessie olpc http://mirror.switch.ch/ftp/mirror/debian/`

You may need a little patience, because it may take quite a while depending on your setup. In the worst case you could meet with your friends and go outside for a walk, it will be done when you return...

* Get your [bind mounts](https://unix.stackexchange.com/questions/198590/what-is-a-bind-mount) correct (for _chroot_)

`mount -o bind /dev olpc/dev`

`mount -o bind /proc olpc/proc`

`mount -o bind /sys olpc/sys`

`mount -o bind /tmp olpc/tmp`

`cp /etc/resolv.conf olpc/etc/resolv.conf`

* Now we can switch to our recently downloaded system and adjust it to our needs.

`chroot olpc`

* Modify _/etc/apt/sources.list_ (replace mirror according to your country)

`deb http://mirror.switch.ch/ftp/mirror/debian/ jessie main contrib non-free`

`deb-src http://mirror.switch.ch/ftp/mirror/debian/ jessie main contrib non-free`

`deb http://security.debian.org/ jessie/updates main contrib non-free`

`deb-src http://security.debian.org/ jessie/updates main contrib non-free`

`deb http://mirror.switch.ch/ftp/mirror/debian/ jessie-updates main contrib non-free`

`deb-src http://mirror.switch.ch/ftp/mirror/debian/ jessie-updates main contrib non-free`

* Update the package list with _'apt-get update'_

* Add the hostname of your machine

`echo "kabul" > /etc/hostname`

and also add the same hostname to _/etc/hostname_ right after 'localhost'

* Install the correct locales depending on your country

`apt-get install locales`

`dpkg-reconfigure locales`

* Install essential software

`apt-get install wpasupplicant rpm2cpio wget acpid acpi olpc-kbdshim olpc-powerd olpc-xo1-hw initramfs-tools`

* Create your default user

`adduser antifa`

* Set the root password

`passwd`

* Install the desktop environment (_openbox_ is probably the best choice, because _mate_ is very slow and _qvwm_ is no longer maintained)

`apt-get install xserver-xorg xserver-xorg-video-geode openbox`

* Download some OLPC Linux kernel or build your own (see below)

`[...]`

`rm kernel-3.10.0_xo1-20130716.1755.olpc.c06da27.i686.rpm`

* Get the WiFi firmware

`mkdir /lib/firmware`

`cd /lib/firmware`

`wget -O usb8388.bin http://dev.laptop.org/pub/firmware/libertas/usb8388-5.110.22.p22.bin`

* Remove the old _/boot/olpc.fth_ file and write your own

`\ Debian Jessie for XO`

`visible`

`" last:\boot\initrd.img" to ramdisk`

`" last:\boot\vmlinuz" to boot-device`

`" console=tty0 fbcon=font:SUN12x22 root=/dev/mmcblk0p1" to boot-file`

`boot`

* Create a swapfile

`dd if=/dev/zero of=/swapfile bs=1M count=512`

`mkswap /swapfile`

* Clean the package cache

`apt-get clean`

* Replace the contents of _/etc/fstab_

`/dev/mmcblk0p1  /         ext4    defaults,noatime,errors=remount-ro  0 0`

`/swapfile none  swap    sw              0       0`

`devpts     /dev/pts  devpts  gid=5,mode=620   0 0`

`tmpfs      /dev/shm  tmpfs   defaults,size=50m         0 0`

`proc       /proc     proc    defaults         0 0`

`sysfs      /sys      sysfs   defaults         0 0`

`/tmp            /tmp            tmpfs         rw,size=50m 0 0`

`vartmp          /var/tmp        tmpfs         rw,size=50m 0 0`

`varlog          /var/log        tmpfs         rw,size=20m 0 0`

* You may add "vm.swappiness=5" to the end of _/etc/sysctl.conf_. By default, this value is 60, meaning that if your RAM is more than 40% full, the _XO-1_ will start swapping data from RAM to the SD card. This changes it to wait until your RAM is 95% full, which reduces the wear on your SD card.

* "Power on the XO-1 with the SD card NOT in the slot (so you boot into Sugar). Plug in the SD card once the XO is fully booted, remove the SD card's "/etc/modprobe.d/" folder, and copy the /etc/modprobe.d/ folder from your XO to the SD card." (I don't know if this is a problem when you built your own kernel - because of missing modules... I countered these doubts by compiling all of the features directly into the kernel. This probably needs a _FIX_.)

* After a reboot, the system goes to sleep by itself sometimes.

* The _XO-1_ will not sleep on lid close. However, sleeping from the power menu does work.

* The screen output may become corrupted when memory usage is high (This happens on Sugar, at least for me, as well). To fix this, log into a shell with Control-Alt-F1 (F1 is the key to the right of the search key), and log in. Run "sudo systemctl stop [your display manager, usually either lightdm, slim, kdm, or gdm]". Then run "su" to log in as root and "Xorg -configure" to create an _xorg.conf_ file. Edit the file "_/root/xorg.conf.new_". At the end of the the "Device" section, add this line and copy the file to _/etc/xorg.conf_.

`Option     "MigrationHeuristic" "greedy"`

* Suspend only turns the LCD screen off after you unplug the XO.

## Build your own Linux kernel

* Clone the git repository, you will need at least 1.5 GBytes free

`git clone git://dev.laptop.org/olpc-kernel`

`cd olpc-kernel/`

* Chose the appropriate branch

`git checkout olpc-3.10`

or _x86-3.3_ or _x86-3.3-2018_, I don't know the [difference](http://dev.laptop.org/git/olpc-kernel).

* Clean the source tree

`make clean distclean`

* Copy existing config and load it later in menuconfig

`cp arch/x86/configs/xo_1_defconfig .config`

* Make your changes

`make menuconfig`

I usually enable _Pegasus_ USB-to-LAN, _Tun/Tap_, _Netfilter_, _DVB_, _NFS_, etc...

* Clean the source tree and reset the kernel-package parameters

`make-kpkg clean`

* Now, compile the kernel

`fakeroot make-kpkg --initrd --revision=1.0.custom kernel_image`

and then you'll find your kernel _.deb_ in the parent directory.

## More software

My SD-Card is large enough to install almost every software I might need in the future... I just like to be prepared for different use cases and environments.

`aptitude install apache2 atril bareftp bluetooth bluez build-essential busybox bzip2 cheese cmatrix conky cowsay cryptsetup cups curl debootstrap dkms dosbox eom fakeroot ffmpeg figlet file firefox-esr firmware-linux firmware-linux-free firmware-linux-nonfree galternatives ghex gimp git gzip hasciicam idesk imagemagick iptables iw lame less lighttpd lirc live-build lynx micropolis mplayer2 mpv mysql-common nautilus nestopia netsurf nmap openttd openvpn pluma scummvm stellarium socat sox syslinux sysv-rc-conf task-ssh-server thunar tor torbrowser-launcher torsocks traceroute transmission unrar unzip vlc vlc-nox wget whois wine wireshark wodim wpasupplicant xchat xinit xournal xtightvncviewer xtrlock zenity zsnes p7zip mpd mpc nfs-common nfs-kernel-server`

...and sometimes even more games

`aptitude install an bambam ballerburg beneath-a-steel-sky bomberclone flight-of-the-amazon-queen drascula etw fceux freecol freeciv freecraft freedink etoys freedroid freedroidrpg colobot gbrainy funnyboat freetennis gnuboy-sdl gnugo`
