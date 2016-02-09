# Running HuBoard Locally

## Clone from the Active Development Repo

    git clone git@github.com:huboard/huboard-web.git

## General Dependencies

1. Ruby 2.2.* | [Install](https://www.ruby-lang.org/en/documentation/installation/) | `rvm use 2.2.1`
2. Node.js 4.2.* | [Install](https://nodejs.org/en/download/)
3. [VirtualBox](https://www.virtualbox.org/wiki/Downloads) (free) or [VMware](https://www.vagrantup.com/vmware/)
4. [Vagrant](http://www.vagrantup.com/downloads.html)

## Install Vagrant Dependencies

    gem install puppet
    gem install librarian-puppet
    librarian-puppet install

## Setup Vagrant with a Virtual Machine

    vagrant up

## Connect to VM and install more dependencies

    vagrant ssh
    cd /srv/huboard
    bundle install

## Register App for Github OAuth

Go to https://github.com/settings/applications -> Developer Applications -> Register new application to get the app keys needed for OAuth.

- Homepage: `http://localhost:3001`
- Callback: `http://localhost:3001`

## Configure Your App

    cp .env.example .env

Edit [`.env`](https://github.com/huboard/huboard-web/blob/master/.env.example) to set the Client ID and Client Secret provided by Github when you registered the application.

## Setup Ember CLI

HuBoard uses [Ember.js](http://emberjs.com/) for its client side script. First, download and install [Node.js](https://nodejs.org/en/). Then from the local machine (NOT the VM, ember-cli's watcher can't seem to keep up with the VM's file changes):

    # Install bower in project root
    npm install

    # Install ember-specific dependencies
    cd ember-app
    npm install ember-cli -g
    npm install
    ember build

## Developing with Ember

Start the ember watcher so that it recompiles the client code on file change.

```
cd ember-app
ember build --watch`
```

##Start the Server
    
    vagrant ssh
    cd /srv/huboard
    bundle exec rails s -b 0.0.0.0
