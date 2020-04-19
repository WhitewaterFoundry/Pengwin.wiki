# Install and upgrade

Download the .deb file from the [releases page](http://github.com/cli/cli/releases/latest). Look for the **gh_*_linux_amd64.deb** 

Assuming that you downloaded the file in your Downloads folder:

`cd ~/winhome/Downloads` or change to the directory where you downloaded it.

Install the downloaded file

```
sudo dpkg -i gh_*_linux_amd64.deb
gh help
```

Go to any of your cloned repositories and for example type:

```
gh pr list
```

For more information: (https://cli.github.com/manual)