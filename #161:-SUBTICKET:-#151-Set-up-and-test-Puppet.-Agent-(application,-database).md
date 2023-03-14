# Job Description

Hi,

` #Ticket7 `

After today's class session and after finishing the previous ticket, do lab 2.2 (Set up and test Puppet).
The lab document is in MS teams as usual.

Cheers
Manager

## Servers Involved

- ` Management `

## Team Member

- ` Greg Seal (SEALGP1) `

## Commands Used

### Install puppet on node

` sudo apt update `

` sudo apt install wget `

` curl -O https://apt.puppet.com/puppet6-release-bionic.deb `

` sudo apt install ./puppet6-release-bionic.deb `

` sudo apt update `

` sudo apt install  puppet-agent `


### Contents within /etc/hosts/

     127.0.0.1 localhost
     68.218.47.185 mgmt-x.foo.org.nz

### Puppet Agent Config File
/etc/puppetlabs/puppet/puppet.conf

     [server]
     vardir = /opt/puppetlabs/server/data/puppetserver
     logdir = /var/log/puppetlabs/puppetserver
     rundir = /var/run/puppetlabs/puppetserver
     pidfile = /var/run/puppetlabs/puppetserver/puppetserver.pid
     codedir = /etc/puppetlabs/code
     dns_alt_names=puppetmaster,puppetserver

     [main]
     server = mgmt-x.foo.org.nz
     certname = db-x.foo.org.nz
     environment = production
     runinterval = 1h

### To start puppet

` sudo systemctl start puppet `

` sudo systemctl enable puppet `

### check and refresh connection with puppetserver

` sudo /opt/puppetlabs/bin/puppet agent --test `

![image](https://user-images.githubusercontent.com/83617997/222938417-1f746f37-df87-4c1c-b9cd-e0b11f0cfffe.png)
