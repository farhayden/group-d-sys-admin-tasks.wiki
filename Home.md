# Welcome to the group-d-sys-admin-tasks wiki!

Team Members:

- Gregory Seal
- Francis Hayden

## Group-d Server Details

- (Puppet Master) Management Server IP address ` 20.70.177.159 ` ` 10.2.0.8 ` (master) mgmt-x.foo.org.nz  (agent) mgmt-agent.foo.org.nz 
- (Puppet Agent) Application Server IP address ` 68.218.47.162 ` ` 10.2.0.5 ` app-x.foo.org.nz 
- (Puppet Agent) Backup Server IP address ` 68.218.47.144 ` ` 10.2.0.4 ` backup-x.foo.org.nz 
- (Puppet Agent) Database Server IP address ` 68.218.47.185 ` ` 10.2.0.6 ` db-x.foo.org.nz 

## SSH Into Servers Using Bash

 - open a ` git bash ` terminal
 - type command: ` ssh group-d@ ` followed by the IP address of the server you wish to connect to. For example `ssh group-d@20.70.177.159 `
 - enter the servers password when prompted

- NOTE: this ` SSH ` method will be no longer viable in the second term as we will be using a different process, this section will be updated when we know the details of the new login process.

 ## Useful Commands / Locations

 Clear cache ` sudo sync && sudo echo 3 | sudo tee /proc/sys/vm/drop_caches `
 
 Refresh puppet on agent nodes ` sudo /opt/puppetlabs/bin/puppet agent --test `
 
 Site.pp (to manage modules run on each node) ` /etc/puppetlabs/code/environments/production/manifests/site.pp `
 
 Modules folder (add modules here) `/etc/puppetlabs/code/modules `

## Module Structure

```
 module_name
   ├── files
   ├── templates
   │      └── module_name.conf.erb
   └── manifests
          └── init.pp
```
