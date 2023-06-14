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

- ` Francis Hayden (HAYDEFA1) `

## Commands Used

- Checking ram (human readable format)

` free -h `

- Updating package list

` sudo apt-get update -y `

- Set up hostname resolution for servers Management and Database on Management servers' ` /etc/hosts ` file

` sudo vim /etc/hosts `

` <external ip address> mgmt-x.foo.org.nz `

` <external ip address> db-x.foo.org.nz `

- Install Puppet Server on Master node (version 6)

` sudo apt update `
` sudo apt install wget `
` curl -O https://apt.puppet.com/puppet6-release-bionic.deb `
` sudo apt install ./puppet6-release-bionic.deb `

` sudo apt-get update -y `

- Check for directory ` /etc/puppetlabs/code/environments/production/manifests/ ` if it doesn't exist create it

` cd /etc/puppetlabs/code/environments/production/manifests/ `

- Making the ` site.pp ` file inside the ` /manifests/ `

` sudo touch site.pp `

- Open the ` puppetserver ` file

` sudo nano /etc/default/puppetserver `

- In the ` puppetserver ` file, modify the following line to change the memory size to 250 megabites

` JAVA_ARGS="-Xms250m -Xmx250m -Djruby.logger.class=com.puppetlabs.jruby_utils.jruby.Slf4jLogger" `

- Restart puppetmaster

` systemctl restart puppetmaster `

## Screenshots

- Checking available ram (human readable format)

![available-ram](https://user-images.githubusercontent.com/83618008/222867927-67f7f9a7-39b4-41dd-9e1b-cedd00d6b977.png)

- Updating package list

![sudo-apt-install](https://user-images.githubusercontent.com/83618008/222557500-1f9ff59b-180a-46df-95fe-c4c1cc888488.png)

- Set up hostname resolution for servers Management and Database on Management servers' ` /etc/hosts ` file

![etc-hosts-file](https://user-images.githubusercontent.com/83618008/222938123-8737e5d9-7097-455b-aa94-71a0fa64d20f.png)

- ` puppetserver ` service status

![puppet-erver-status](https://user-images.githubusercontent.com/83618008/222931524-4d9c3c74-3402-40f9-bbf5-9cb3d7ea3fb0.png)

- Puppet configuration file

![puppet-conf-file](https://user-images.githubusercontent.com/83618008/222938302-14722701-0b2f-4408-bcda-a5308752470d.png)

- list requested and signed certificates

![list-certificates](https://user-images.githubusercontent.com/83618008/222938392-706be462-9863-425e-b552-25d50e7a971c.png)

- Signing of the requested certificate

![signed-certiifate](https://user-images.githubusercontent.com/83618008/222938594-65203b42-a5c9-4a02-97f7-39112c55fe4e.png)

## Files Altered

**/etc/hosts**

     127.0.0.1 localhost
     127.0.0.1 mgmt
     <mgmt internal ip address> puppetmaster
     <mgmt internal ip address> puppet
     <mgmt internal ip address> mgmt.foo.org.nz
     # The following lines are desirable for IPv6 capable hosts
     ::1 ip6-localhost ip6-loopback
     <ipv6 ip> ip6-localnet
     <ipv6 ip> ip6-mcastprefix
     <ipv6 ip> ip6-allnodes
     <ipv6 ip> ip6-allrouters
     <ipv6 ip> ip6-allhosts

**/etc/puppetlabs/puppet/puppet.conf**

     # This file can be used to override the default puppet settings.
     # See the following links for more details on what settings are available:
     # - https://puppet.com/docs/puppet/latest/config_important_settings.html
     # - https://puppet.com/docs/puppet/latest/config_about_settings.html
     # - https://puppet.com/docs/puppet/latest/config_file_main.html
     # - https://puppet.com/docs/puppet/latest/configuration.html
     [server]
     vardir = /opt/puppetlabs/server/data/puppetserver
     logdir = /var/log/puppetlabs/puppetserver
     rundir = /var/run/puppetlabs/puppetserver
     pidfile = /var/run/puppetlabs/puppetserver/puppetserver.pid
     codedir = /etc/puppetlabs/code
     dns_alt_names = puppetmaster,puppet,mgmt.foo.org.nz
     
     [main]
     certname = mgmt.foo.org.nz
     server = mgmt.foo.org.nz
     runinterval = 1h
     strict_variables = true



## Problems Encountered

The original management had several issues with the ram memory allocation for the starting/restarting of puppetserver. After half a day of troubleshooting and trial and error we decided as a team to try the install on another server and it was successful after the first attempt.

We have decided to switch server roles going forward by making the ` Database ` server the ` Management ` server.

The original server we chose had alot of bugs and would not start puppet master even after changing the ram size in the ` /etc/default/puppetserver ` directory file. We will be having a look at what went wrong and making a ticket for the studio 5&6 Operations Engineering team for some more experienced troubleshooting and analysis.

  










