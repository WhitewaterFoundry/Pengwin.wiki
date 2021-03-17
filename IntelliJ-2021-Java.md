Recently JetBrains shipped the IntelliJ 2021.1 EAP with an interesting addition. The possibility to compile and run Java programs whose source code is in WSL2. Everything from the Windows version of the IDE.

https://blog.jetbrains.com/idea/2021/01/intellij-idea-2021-1-eap-1/

https://blog.jetbrains.com/idea/2021/02/intellij-idea-2021-1-eap-5/

# Install Java in Pengwin

Let's prepare Pengwin for run Java project from IntelliJ:

1. Install SDK Man from pengwin-setup. SDK Man is a very versatile distribution manager, where you can install and update not only any supported Java version but also Ant, Gradle, Maven, and many other tools. (https://sdkman.io/sdks)
```bash
$ pengwin-setup update
$ pengwin-setup install PROGRAMMING JAVA
$ source /etc/profile.d/sdkman.sh
```
2. List the JVM available and install one of them or simply install the default one.
```bash
$ sdk list java
$ sdk install java 11.0.3.hs-adpt # For example
```
Or the default
```bash
$ sdk install java
```
![](https://github.com/WhitewaterFoundry/Pengwin/raw/master/docs/images/1057abb5-bb6d-4d01-830f-b6a72338d233%5B1%5D.png)
# Create a new project in IntelliJ

1. Create a new Java project. You can choose Java, Gradle, or Maven.
2. Choose the just installed JDK from the drop-down
![](https://github.com/WhitewaterFoundry/Pengwin/raw/master/docs/images/cc0ea3bd-76b5-44e3-ac80-6724240668c1.png)
3. Remember to create the project in Pengwin home: \\wsl$\WLinux\home\user
![](https://github.com/WhitewaterFoundry/Pengwin/raw/master/docs/images/c7cdb4c4-25ff-4025-91e0-c5ffb9eabd98.png)
5. Now refresh the Gradle project (or maven) in IntelliJ and you are ready to start coding, at the IO speed of Linux on Windows:
![](https://github.com/WhitewaterFoundry/Pengwin/raw/master/docs/images/6c9c5ca3-329a-4f31-ad70-fa59e091bf62.png)

# Additional instructions for Maven
Maven needs some more tweaks:

1. If you haven't installed java from apt, create a symbolic link from the default path
```bash
$ sudo ln -s "$(which java)" /usr/bin/java
$ sudo ln -s "$(which javac)" /usr/bin/javac
```
2. Install Maven using SDKMAN
```bash
$ sdk install maven
```
# Permission problems

Sometimes IntelliJ creates the project and its own cache directory as root, and then itself fails due to permission problems. To fix that execute:

```bash
$ cd
$ sudo chown user:user -R .cache # Replace 'user' by your username
$ sudo chown user:user -R untitled # Replace 'user' by your username and 'untitled' by your project folder
```