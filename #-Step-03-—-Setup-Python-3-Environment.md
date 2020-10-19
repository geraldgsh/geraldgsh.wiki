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

## Setting Up a Virtual Environment

Virtual environments enable users to have an isolated space on  server for Python projects, ensuring that each projects can have its own set of dependencies that won’t disrupt any of your other projects.

Setting up a programming environment provides greater control over Python projects and over how different versions of packages are handled. This is especially important when working with third-party packages.

You can set up as many Python programming environments as you would like. Each environment is basically a directory or folder on your server that has a few scripts in it to make it act as an environment.

While there are a few ways to achieve a programming environment in Python, we’ll be using the <code><b>venv</b></code> module here, which is part of the standard Python 3 library. Let’s install venv by typing:

```
$ sudo apt install -y python3-venv
```

Or pipenv:

```
$ pip3 install pipenv
```

With this installed, users are ready to create environments. Let’s either choose which directory to put Python programming environments in, or create a new directory with <code><b>mkdir</b></code>, as in:

```
$ mkdir todolist
$ cd todolist
``` 

Once in the directory where the environments lives in, create an environment by running the following command:

```
$ python3 -m venv todolist
```

Essentially, <code><b>pyvenv<b><code> sets up a new directory that contains a few items which we can view with the ls command:

```
$ ls todolist
```
```
Output
bin include lib lib64 pyvenv.cfg share
```

Together, these files work to make sure projects are isolated from the broader context of the server, so that system files and project files don’t mix. This is good practice for version control and to ensure that each projects has access to the particular packages that it needs. Python Wheels, a built-package format for Python that can speed up your software production by reducing the number of times to compile, will be in the Ubuntu 20.04 share directory.

To use this environment, users need to activate it, which can be achieved by typing the following command that calls the activate script:

```
$ source my_env/bin/activate
```

Command prompt will now be prefixed with the name the environment, in this case it is called todolist. Depending on what version of Debian Linux, the prefix may appear somewhat differently, but the name of the environment in parentheses should be the first thing one the line:

```
(todolist) sammy@ubuntu:~/environments$
```

This prefix lets user know that the environment todolist is currently active, meaning that when user create programs here they will use only this particular environment’s settings and packages.