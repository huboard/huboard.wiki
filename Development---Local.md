# Running HuBoard Locally

## Clone from the Active Development Repo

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
    cd /srv/huboard
    bundle install

## Register App for Github OAuth

Go to https://github.com/settings/applications -> Developer Applications - > Register Newand register your
application to get the application keys needed for OAuth.

- Homepage: `http://localhost:3000`
- Callback: `http://localhost:3000`

## Configure Your App

    cp .env.sample .env

Edit `.env` to set the Client ID and Client Secret provided by
Github when you registered the application.

#Start the Server
    cd /srv/huboard
    bundle exec rails s -b 0.0.0.0

# Developing Javascript locally

The new HuBoard UI is built using emberjs and using ember-tools to build the
UI's javascript files. In order to develop locally you will need to have
ember-tools watch the files and build it automatically

`cd ember`
`npm install ember-tools`
`ember build -w`

