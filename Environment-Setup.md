# Environment Setup

## Prerequisites
* Ruby (For Cookbook Authoring): [https://www.ruby-lang.org/en/installation/](https://www.ruby-lang.org/en/installation/)
* Virtualbox: [http://virtualbox.org/](http://virtualbox.org/)
* Chefdk: [http://downloads.getchef.com/chef-dk/](http://downloads.getchef.com/chef-dk/)
* Vagrant: [https://www.vagrantup.com/downloads](https://www.vagrantup.com/downloads)

## Steps to install
* `vagrant up`

## Installing Backend App (Notes)
* Set NODE_ENV env variable to pull your environment file if you want to change port / db settings etc. 
** For instance, env/aldine.js will be used if you do `export NODE_ENV=aldine`

### Mongo
* set port and dbpath e.g. `mongod --port=27308 --dbpath=/srv/hpf/db`

