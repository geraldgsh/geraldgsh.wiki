# Prerequisites

In order to complete this tutorial, you should have a non-root user with <code><b>sudo</b></code> privileges on an Ubuntu 20.04 server. To learn how to achieve this setup, follow this [initial server setup guide](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-20-04).

An article [An Introduction to the Linux Terminal](https://www.digitalocean.com/community/tutorials/an-introduction-to-the-linux-terminal) useful for becoming better oriented with the terminal.

# Setting Up Python 3

Ubuntu 20.04 and other versions of Debian Linux ship with Python 3 pre-installed. To make sure that versions are up-to-date, update and upgrade the system with the apt command to work with Ubuntu’s Advanced Packaging Tool:

```
$ sudo apt update
$ sudo apt -y upgrade
```

The -y flag will confirm that we are agreeing for all items to be installed..

Once the process is complete, check the version of Python 3 that is installed in the system by typing:

```
$ python3 -V
```

To manage software packages for Python, let’s install pip, a tool that will install and manage programming packages. Learn more about modules or packages that can be install with pip by reading [“How To Import Modules in Python 3.”](https://www.digitalocean.com/community/tutorials/how-to-import-modules-in-python-3)

```
$ sudo apt install -y python3-pip
```

Python packages can be installed by typing:

```
$ pip3 install package_name
```

There are a few more packages and development tools to install to ensure a robust setup for programming environment:

```
$ sudo apt install -y build-essential libssl-dev libffi-dev python3-dev
```
<br>


