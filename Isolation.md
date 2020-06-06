## Introduction

Dockie does not provide isolation from the host system and namespaces were not designed with security in mind. The recommended option for true isolation is via virtualisation. This page explains how to isolate Dockie guests to a certain degree.

## Install the `virt-viewer` package

There are a few front ends for KVM/QEMU but virt-viewer is the one we are going to use for this.

## Download Alpine

We will use Alpine for the VM as it's a reliable lightweight distro. Download the latest version for your architecture on the [Alpine Linux downloads page](https://alpinelinux.org/downloads/).

## Create an alpine VM

Create an alpine VM with:

* The ISO we just downloaded
* As much RAM as desired
* Same for the storage

## Install Alpine

* Run the VM
* Login as "root"
* [Follow the prompts](https://wiki.alpinelinux.org/wiki/Install_to_disk).
* `reboot`

## Setup SSH access

* Login with the password you set earlier
* Get your local IP address with

```
# ifconfig | awk '/192/ {print $2}'
```

* Add a `dockie` user:

```
# adduser dockie
```