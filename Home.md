## WLinux wiki

### Setup

**1. Installing from Microsoft Store.**

See [Windows 10 Installation Guide](https://docs.microsoft.com/en-us/windows/wsl/install-win10#install-your-linux-distribution-of-choice) from Microsoft.com.

**2. Building from source.**

See [BUILDING.md](https://github.com/WhitewaterFoundry/WLinux/blob/master/BUILDING.md).

**3. Initial setup:**

**3.1. Creating a UNIX user.**

See [Initializing a newly installed distro](https://docs.microsoft.com/en-us/windows/wsl/initialize-distro) from Microsoft.com.

**3.2. The shell.**

See [The Bash Guide](https://guide.bash.academy/).

**3.3 Installing packages.**

See [Debian package management](https://www.debian.org/doc/manuals/debian-reference/ch02.en.html#_debian_package_management_prerequisites) from the Debian project.

### Additional Tasks

**4.1. Using GUI apps.**

1. Install, configure, and run X client on Windows 10. [X410](http://afflnk.microsoft.com/c/1291904/459838/7593?prodsku=9NLP712ZMN9Q&u=https%3A%2F%2Fwww.microsoft.com%2Fen-us%2Fstore%2Fp%2Fx410%2F9NLP712ZMN9Q) is recommended.

2. Install your Linux GUI app (expect a big download, often 500MB-1GB):

`$ sudo apt-get install gedit -y`

3. Run your Linux GUI app:

`gedit`

**4.2. Accessing C:**

C:\ is mounted under /mnt/C/
