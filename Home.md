* [Introduction](https://github.com/cristianrz/dockie/wiki#introduction)
* [Installation](https://github.com/cristianrz/dockie/wiki#installation)
* [Usage](https://github.com/cristianrz/dockie/wiki#usage)
* [FAQ](https://github.com/cristianrz/dockie/wiki/FAQ)

# Introduction

Dockie is root file system manager with an interface similar to Docker's. It uses PRoot in the background. It does not require any root privileges and allows you to create, manage and destroy environments easily. Dockie allows downloading images either from the LXC Image Server or from the Docker Hub. You can get an Arch Linux environment and enter it with just:

```
dockie run archlinux:current /bin/bash -l
```

The main use cases for Dockie are:

* build packages from source without polluting your environment
* use packages not available for your distro
* checkout other distros from the command line point of view
* test things on a clean environment
* try software for a different architecture without using a VM

# Installation

There are two installation methods:

* [AppImage](https://github.com/cristianrz/dockie/wiki#appimage-only-x86_64): the recommended installation method if you have a 64 bit processor (which you are most likely). It embeds PRoot inside the image. If you just want the Dockie script or you already have PRoot, it's probably better if you use the method below.
* [From source](https://github.com/cristianrz/dockie/wiki#all-architectures): if you are using Android, a 32-bit processor or any other obscure device, or you don't want to embed PRoot inside Dockie.

## AppImage (only x86_64)

For this you are going to need:

* git
* make

### Executable

Clone the dockie-appimage repo:

```
git clone https://github.com/cristianrz/dockie-appimage.git
cd dockie-appimage
```

Get the latest version of appimagetool from the [releases page on Github](https://github.com/AppImage/AppImageKit/releases) and put it on the dockie-appimage directory.

Get the latest version of PRoot from the [pipelines page on Gitlab](https://github.com/AppImage/AppImageKit/releases) and put it on the dockie-appimage directory.

Build the AppImage:

```
make
chmod a+x dockie-x86_64.AppImage
```

During the `make` step, you can decide whether you will use the LXC image server or the Docker Hub.

Now you can use Dockie with:

```
./dockie-x86_64.AppImage
```

feel free to rename it and/or move it wherever you want.

### Man page

If you want to have the man page available, you can do it with

```
# curl https://raw.githubusercontent.com/cristianrz/dockie/master/dockie.1 >/usr/local/share/man/man1/dockie.1
```

## All architectures

### Install PRoot

Dockie uses PRoot to execute commands inside the guests, to install it:

* If you are using Android/Termux:

```
$ pkg install proot
```

* If you are using Ubuntu/Debian based:

```
# apt install proot
```

* If you are using Arch based:

```
$ git clone https://aur.archlinux.org/proot.git
$ cd proot
$ makepkg -si
```

* Other distros: get the latest proot pre-compiled binary from [their website](https://proot-me.github.io/#downloads) and `cp proot /usr/local/bin`.


### Install dockie

```
$ curl -L https://github.com/cristianrz/dockie/archive/master.zip >dockie.zip
$ unzip dockie.zip
$ cd dockie-*
$ ./INSTALL
```

During the `INSTALL` step, you can decide whether you will use the LXC image server or the Docker Hub.

# Usage

## Main commands

Get a remote root filesystem containing Alpine Linux
set it up and chroot into it with a single command:

```
$ dockie run --name my_alpine alpine:3.11 /bin/sh -l
[...]
(bdf6d5c8bd01) localhost:~#
```

From the previous command, the target image has two parts, `alpine` and `3.11`. The first is the name of the distro. For LXC images, you can find a list of the distros on their [image server](https://images.linuxcontainers.org/images/). `3.11` is the tag of the image, if you [click on the respective image](https://uk.images.linuxcontainers.org/images/alpine/), you can find the different tags.

Now we are inside alpine, lets print something and leave:

```
(bdf6d5c8bd01) localhost:~# date
Mon May 11 16:29:23 UTC 2020
(bdf6d5c8bd01) localhost:~# exit
$
```

You can find what images are available depending on which version of Dockie you are using:

```
$ dockie search
https://images.linuxcontainers.org/images
```

The previous command will point you to the URL from where Dockie is pulling the images. You can check the available images from the browser. 
 
Having said that, let's now get a Void Linux current image without using it for now:

```
$ dockie run --name my_void voidlinux:current
```

see what we got so far:

```
$ dockie ps
ROOTFS ID     IMAGE               CREATED              NAME
10bb67ac8c79  voidlinux:current   2020-05-11 17:30:42  my_void
bdf6d5c8bd01  alpine:3.11         2020-05-11 17:28:16  my_alpine
```

and now delete them both:

```
$ dockie rm 10bb67ac8c79
$ dockie rm bdf6d5c8bd01
```

but the images remain available locally in case you want to use them again:

```
$ dockie images
REPOSITORY          CREATED               SIZE
alpine:3.11         2020-05-11 17:28:16   7.9MB
voidlinux:current   2020-05-11 17:30:42   230MB
```

we can also delete them

```
$ dockie image rm alpine:3.11
$ dockie image rm voidlinux:current
```

## GUI apps

Some distros, like Alpine, allow running GUI software under Dockie.

Let's first create an Alpine guest and install Firefox and some fonts:

```
$ dockie run alpine:3.11
2ac812ebb828
$ dockie exec 2ac812ebb828 /sbin/apk add firefox-esr ttf-ubuntu-font-family
```

Now run Firefox:

```
$ dockie exec -g 2ac812ebb828 /usr/bin/firefox
```

## Other commands

Also, other commonly Docker subcommands are available:

| **Command** | **Description**                        |
| ---         | ---                                    |
| `exec`      | Run a command in a root filesystem     |
| `images`    | List images                            |
| `ls`        | List root filesystems                  |
| `import`    | Import the contents from a tarball to create an image |
| `pull`      | Pull an image                          |
| `rm`        | Remove one or more root filesystems    |
| `run`       | Run a command in a new root filesystem |
| `search`    | Search the image server for new images |

For more information on a command:

```
$ dockie COMMAND
```

And for more detailed instructions in the Dockie manual:

* [online](https://github.com/cristianrz/dockie/blob/master/dockie.1.md)
* `man dockie` if either Dockie has been installed from source or the `dockie.1.gz` file is inside a directory contained in the MANPATH (you can check this with `manpath`).

For other questions you can have a look at the [FAQ section](https://github.com/cristianrz/dockie/wiki/FAQ) for other questions.