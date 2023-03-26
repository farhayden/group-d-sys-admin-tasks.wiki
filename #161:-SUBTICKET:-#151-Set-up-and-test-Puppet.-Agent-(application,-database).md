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
     127.0.0.1 Database
     10.2.0.8 puppetmaster
     10.2.0.8 puppet
     10.2.0.8 mgmt.foo.org.nz
     # The following lines are desirable for IPv6 capable hosts
     ::1 ip6-localhost ip6-loopback
     fe00::0 ip6-localnet
     ff00::0 ip6-mcastprefix
     ff02::1 ip6-allnodes
     ff02::2 ip6-allrouters
     ff02::3 ip6-allhosts

### Puppet Agent Config File
/etc/puppetlabs/puppet/puppet.conf

     [main]
     certname = db.foo.org.nz
     server = puppetmaster
     runinterval = 1h
     strict_variables = true

### To start puppet

` sudo systemctl start puppet `

` sudo systemctl enable puppet `

### check and refresh connection with puppetserver

` sudo /opt/puppetlabs/bin/puppet agent --test `

![image](https://user-images.githubusercontent.com/83617997/222938417-1f746f37-df87-4c1c-b9cd-e0b11f0cfffe.png)
