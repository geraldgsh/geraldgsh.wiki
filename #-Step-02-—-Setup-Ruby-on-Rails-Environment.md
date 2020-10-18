# Prerequisites
## Install Dependencies

Install the curl and other required packages for Ruby on Rails installation.

```
$ sudo apt update

$ sudo apt install -y curl gnupg2 dirmngr git-core zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev software-properties-common libffi-dev

$ sudo apt autoremove

```

## Install Node.js

Rails need a Javascript runtime for application development in Linux. So, for that, we will install the LTS version of Node.js (v12.x).

```
$ curl -sL https://deb.nodesource.com/setup_14.x | sudo -E bash -

$ sudo apt install -y nodejs

$ node -v

$ sudo apt autoremove 

```

## Install Yarn

Add the Yarn repository in case if you want to install the Yarn package manager to manage packages.

```
$ curl -sL https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -

$ echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
```

Install Yarn with the below command.

```
$ sudo apt update && sudo apt install -y  yarn

$ yarn -v
```
<br>

# Install Ruby

## Using rbenv (Recommended)

The <code><b>rbenv</b></code> lets you install and manage the versions of Ruby easily, and it is lighter than RVM.

To install <code><b>rbenv</b></code> on your system, run the below commands. The below commands will install <code><b>rbenv</b></code> into your home directory and set appropriate environment variables.

```
$ cd
$ git clone https://github.com/rbenv/rbenv.git ~/.rbenv
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
$ echo 'eval "$(rbenv init -)"' >> ~/.bashrc
$ exec $SHELL

$ git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build
$ echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bashrc
$ exec $SHELL
```

Install the latest version of Ruby (v2.7.1)

```
$ rbenv install 2.7.1
```

Set Ruby v2.7.1 as the default version for all login shells.

```
rbenv global 2.7.1
```

Check the Ruby version.

```
$ ruby -v
```

Install the bundler.

```
$ gem install bundler
```
<br>

## Install Rails

Use gem install rails command to install the latest stable release of Rails.

```
$ gem install rails
```

Check the Rails version.

```
$ rails -v
```

Install dependencies for postgreSQL

```
$ sudo apt-get install postgresql
$ sudo apt-get install libpq-dev
```