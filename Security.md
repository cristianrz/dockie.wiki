There is two types of security when we talk about containers:

1. Security for applications running inside a container
2. Security for applications running outside a container


User namespaces (Docker, LXC) are safer than Dockie/PRoot for case 1. [A chroot is easy to escape](https://github.com/earthquake/chw00t) and you should definitely not run anything fishy inside a Dockie guest. If you do need to run fishy software you may want to have a look at [Qubes OS](https://www.qubes-os.org/).

On the other side, user namespaces (Docker, LXC) reduce the security for case 1 by [making system calls available to a regular user that were not available before](https://blog.araj.me/security-implications-of-user-namespaces/). This does not mean that user namespaces are inherently secure but it's something to be careful about. PRoot on the other side does not open any more surface of the kernel than what is already available.