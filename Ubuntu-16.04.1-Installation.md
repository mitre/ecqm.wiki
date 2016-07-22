# Install Instructions

The following instructions will allow you to set up the eCQM services on Ubuntu 16.04.1.

## Install MongoDB

Follow the instructions at [Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-ubuntu-16-04).

## Install Go

    sudo apt-get install golang

Add the following to your HOME/.profile file

    export GOPATH=$HOME/go

## Install the calculation back end

Follow the instructions at the [node-cqm-engine wiki](https://github.com/mitre/node-cqm-engine/wiki/Ubuntu-16.04.1-Installation).