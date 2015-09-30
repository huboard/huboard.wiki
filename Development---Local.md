# Running HuBoard Locally

## Clone from the Active Development Repo (HuBoard-Web)

    git clone git@github.com:huboard/huboard-web.git

## Choose your ruby

    rvm use 2.2.1

## Install Dependencies

    gem install puppet
    gem install librarian-puppet

## Setup Vagrant with a Virtual Machine

Download [Vagrant](http://www.vagrantup.com/downloads.html) and install it along with [Vmware](http://www.vmware.com/) or [VirtualBox](https://www.virtualbox.org/)

    librarian-puppet install
    vagrant up 
    vagrant ssh
    cd /opt/huboard
    bundle exec shotgun -o 0.0.0.0

## Register App For Github OAuth

Go to https://github.com/settings/applications and register your
application to get the application keys needed for OAuth.

- Homepage URL: Rack: `http://localhost:9393`
- Callback: Rack: `http://localhost:9393/`

## Configure Your App

    cp .env.sample .env

Edit `.env` to set the Client ID and Client Secret provided by
Github when you registered the application.

## Spin up a rack server (flavor of your choice)

Note:
  only if you prefer to work locally

    bundle exec shotgun

# Developing Javascript locally

The new HuBoard UI is built using emberjs and using ember-tools to build the
UI's javascript files. In order to develop locally you will need to have
ember-tools watch the files and build it automatically

`cd ember`
`npm install ember-tools`
`ember build -w`

