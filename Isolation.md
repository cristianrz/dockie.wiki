## Introduction

Dockie does not provide isolation from the host system and namespaces were not designed with security in mind. The recommended option for true isolation is via virtualisation.

This page explains how to isolate Dockie guests to a certain degree. This is useful where you want to create/destroy environments constantly or try different distros at the same time but you don't want your Dockie guests to see your host at all. If you just want a single distro and you are not going to re-install it at any point, using a VM directly (without Dockie) will probably suffice and you can skip this guide.

## Create a VM

* Install your preferred virtualisation software.
    * KVM + QEMU + virt-viewer is recommended.
* Download your preferred distro ISO.
    * Alpine is recommended as it's a reliable lightweight distro. Download the latest version for your architecture on the [Alpine Linux downloads page](https://alpinelinux.org/downloads/).
* Create an alpine VM
    * The ISO we just downloaded
    * As much RAM as desired
    * Same for the storage
* Install your distro
    * For alpine:
        * Run the VM
        * Login as "root"
        * [Follow the prompts](https://wiki.alpinelinux.org/wiki/Install_to_disk).
        * `reboot`

## Setup the VM

Inside the VM:

* Login with the password you set earlier
* Get your local IP address with

```
# ifconfig | awk '/192/ {print $2}'
```

* Add a `dockie` user:

```
# adduser dockie
```

* Install Dockie as per the [Installation section](https://github.com/cristianrz/dockie/wiki#all-architectures) in this wiki.

## Setup dockie-ssh

From the host:

* Clone the dockie-ssh repository

```
$ git clone https://github.com/cristianrz/dockie-ssh.git
$ cd dockie-ssh
```

* Setup SSH access

```
$ sh dockie-ssh-setup
```

* Install dockie-ssh

```
# cp dockie-ssh /usr/local/bin
```

If it worked you should see the following:

```
$ dockie-ssh ps
ROOTFS ID     IMAGE               CREATED              NAME
```

Now you can run all the commands from the host with `dockie-ssh` instead of `dockie`. All your guests will live inside your VM being isolated from the host as much as modern virtualisation can do.