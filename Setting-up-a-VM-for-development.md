Developers should have a copy of the bbcmicro website to play with. This walks the user through what is probably the easiest way to achieve this.

## Requirements

A computer running an operating system capable of running the programs below (Windows, Mc and Linux are all capable) with about 1G spare memory and 10G spare disc space.

### Optional Step - Install a package manager

Having a package manager makes it much easier to manage software - keep it up to date, remember what you have, and uninstall it when you have finished with it. 

* Windows: [Chocolatey](https://chocolatey.org/)
* Mac: [Homebrew](https://brew.sh/)
* Linux: Whatever comes with your distribution, e.g. apt for Debian/Ubuntu or Yum for Centos/Suse/Fedora.

### Install the software

Install the following programs. Consider using the package manager for your operating system to do this as this will make it easier to keep this software up to date in the long term:

* [Vagrant](https://www.vagrantup.com)
* [Virtualbox](https://www.virtualbox.org/)
* [Git](https://git-scm.com/)
* Your favourite editor or IDE

## Creating the VM

Create a directory in a convenient location to host the code. Start up your favourite command line interface and change to the directory. Run the following commands (If the command doesn't work with an error like "Command not found", then check the documentation for your operating system and add the command to the path, or supply the full path to the command.

```
git clone https://github.com/pau1ie/bbcmicro.co.uk.git
cd bbcmicro.co.uk
vagrant up
```

Point your browser at [http://localhost:8080](http://localhost:8080), and you should be able to see a copy of the website.

## Making changes

The directory containing the code is shared with the VM, so any changes made here will be reflected in the website immediately. For example, edit web/includes/config.php in an editor and change the $site_name variable to "My Development Archive". Refresh the page in the browser, and you will see the change straight away! Amazing!