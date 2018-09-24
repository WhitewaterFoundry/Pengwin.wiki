## WLinux wiki

### Frequently Asked Questions

#### How do you pronounce "WLinux"?

Either said "Wa-Linux" or letter "W" then "Linux". It is Linux running on Windows, whoever thought this was going to happen anyways.

#### How can you charge for this, I thought Linux was free software/open source?

Free software and open source does not mean you cannot charge for packaging, redistribution, and services. Take it from the [Free Software Foundation](https://www.gnu.org/philosophy/selling.en.html), curators of the GNU project and authors of the GPL. WLinux fully complies with the GPL and other [applicable licenses](https://github.com/WhitewaterFoundry/WLinux/blob/master/LICENSE.md) by providing the source code for our app. You are free to build WLinux from the source yourself or fork it into your own project.

WLinux offers a paid version of the app through the Microsoft Store. The proceeds from this are used to fund features sought by our user community. In much the same way commercial customers of Canonical improve Ubuntu whose fixes and features then get upstreamed to Debian. We are firm believers in open source, free software, and collaboration.

#### Why didn't the Store version come with x feature listed on the GitHub?

The features listed on the GitHub repo are current as to the rolling version on GitHub. This version is packaged into a new release and posted on the Microsoft Store as soon as our last release is certified by Microsoft and posted on the Store. The certification process for the Store takes about 2-3 weeks so there may be a slight delay between brand new features added and described here in the last 2-3 weeks and the Microsoft Store release. Do note however that the features listed in the Store release description are accurate as to the Store app. We also invite users to clone our repo and build the distro yourself so you can receive and help test the latest changes even before they are released on the Microsoft Store.

### Installation and Setup

**1. Installing from Microsoft Store.**

See [Windows 10 Installation Guide](https://docs.microsoft.com/en-us/windows/wsl/install-win10#install-your-linux-distribution-of-choice) from Microsoft.com.

**2. Initial setup:**

**2.1. Creating a UNIX user.**

See [Initializing a newly installed distro](https://docs.microsoft.com/en-us/windows/wsl/initialize-distro) from Microsoft.com.

**2.2. The shell.**

See [The Bash Guide](https://guide.bash.academy/).

**2.3 Installing packages.**

See [Debian package management](https://www.debian.org/doc/manuals/debian-reference/ch02.en.html#_debian_package_management_prerequisites) from the Debian project.

### Additional Tasks

**3.1. Using GUI apps.**

1. Install, configure, and run X client on Windows 10. [X410](http://afflnk.microsoft.com/c/1291904/459838/7593?prodsku=9NLP712ZMN9Q&u=https%3A%2F%2Fwww.microsoft.com%2Fen-us%2Fstore%2Fp%2Fx410%2F9NLP712ZMN9Q) is recommended.

2. Install your Linux GUI app (expect a big download, often 500MB-1GB):

`$ sudo apt-get install gedit -y`

3. Run your Linux GUI app:

`gedit`

**3.2. Accessing C:**

C:\ is mounted under /mnt/C/

**3.3. Changing Default Shell:**

`chsh -s $(which zsh)`

### Building

See [BUILDING.md](https://github.com/WhitewaterFoundry/WLinux/blob/master/BUILDING.md).
