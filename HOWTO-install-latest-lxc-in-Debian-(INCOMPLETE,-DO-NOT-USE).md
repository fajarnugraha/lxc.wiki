This page contains instructions to install latest lxc version in Debian. Key points:

* Use software from Debian Stable when available
* Use additional software from backports or testing when newer versions are needed
* Use packages from Ubuntu ppa when a compatible binary version is available

All commands must be run as root unless stated otherwise.

### System Requirements
* 64-bit Debian Stable
* at least 4GB free space available
* at least 2GB memory recommended

### Tested Versions
* Debian Stable (7.8)
* linux-image-amd64 3.16+63~bpo70+1
* lxc 1.1

## Step 1: Install Debian Stable with backports enabled

1.1 Install Debian

Debian installation process is not covered here, and should be pretty straight forward. 

1.2 Enable backports

See [the official documentation](http://backports.debian.org/Instructions/#index2h2) for details

```
# echo deb http://http.debian.net/debian wheezy-backports main > /etc/apt/sources.list.d/backports.list
```

1.2 Update kernel

lxc [needs kernel >= 3.12](https://linuxcontainers.org/lxc/getting-started/) for some functionality to work

```
# apt-get update
# apt-get -t wheezy-backports install linux-image-amd64 linux-headers-amd64 linux-libc-dev:amd64
# init 6
```

After reboot, make sure new kernel is active

```
# uname -a
Linux debian 3.16.0-0.bpo.4-amd64 #1 SMP Debian 3.16.7-ckt4-3~bpo70+1 (2015-02-12) x86_64 GNU/Linux
```

Optionally, remove your old kernel
```
# apt-get purge linux-headers-3.2.0-4-common linux-image-3.2.0-4-amd64 linux-kbuild-3.2
```

## Step 2: Install lxc from Ubuntu daily ppa

This step simplify installation steps by using prebuilt binary. If you don't want to use ubuntu's packages, compile your own lxc binary from source (not covered here)

2.1 Install libc6 and other build dependencies from Jessie

```
# cat << END > /etc/apt/sources.list.d/jessie.list
deb http://ftp.us.debian.org/debian/ jessie main
deb-src http://ftp.us.debian.org/debian/ jessie main
END
# cat << END > /etc/apt/preferences.d/pin-jessie
Package: *
Pin: release n=jessie
Pin-Priority: 90
END
# apt-get-update
# apt-get -t jessie install libc6:amd64
# apt-get -t jessie build-dep lxc
```

2.2 Add ubuntu-lxc daily ppa

See [daily ppa page](https://launchpad.net/~ubuntu-lxc/+archive/ubuntu/daily) for details. Use ``precise`` as your ubuntu version, since it is closest to debian wheezy

``
# echo deb http://ppa.launchpad.net/ubuntu-lxc/daily/ubuntu precise main > /etc/apt/sources.list.d/ubuntu-lxc-daily-precise.list
# apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 7635B973
# apt-get update
``


1.2 Enable backports

See [the official documentation](http://backports.debian.org/Instructions/#index2h2) for details

```
# echo deb http://http.debian.net/debian wheezy-backports main > /etc/apt/sources.list.d/backports.list
```

1.2 Update kernel

```
# apt-get update
# apt-get -t wheezy-backports install linux-image-amd64 linux-headers-amd64 linux-libc-dev:amd64
# init 6
```

After reboot, make sure new kernel is active

```
# uname -a
Linux debian 3.16.0-0.bpo.4-amd64 #1 SMP Debian 3.16.7-ckt4-3~bpo70+1 (2015-02-12) x86_64 GNU/Linux
```

Optionally, remove your old kernel
```
# apt-get purge linux-headers-3.2.0-4-common linux-image-3.2.0-4-amd64 linux-kbuild-3.2
```

