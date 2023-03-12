# Synopsis

Hi,

#Ticket 12

Recall from the Operations Report Card that we should be able to disable any user account on our systems within 30 minutes.
One effective way to accomplish this is to use Puppet to manage those accounts.  
Create puppet resources to create and manage 2 user accounts ( one for each team member). Include your group user account.
See https://puppet.com/docs/puppet/5.5/types/user.html for documentation on how to configure the resource.
You should manage in particular the attributes
  name
  ensure
  gid
  home
  password ( use ssh for authentication)
  shell
Note that often it is a good practice to disable an account without removing it. One way to do this is to set the shell to /sbin/nologin.
If you are using ssh keys to log into your servers (a good idea), the "sshkey" attribute can be used to manage those.

Manager

## Servers Involved

- ` Management `

## Team Member

- Greg Seal ` SEALGP1 `

## File Contents added

To add a template to the module

### /etc/puppetlabs/code/environments/production/manifests/site.pp

     node default {}

     node 'db-x.foo.org.nz' {
        include ntp_service
        include sudo
        include user
        package { 'vim': ensure => present }
     }

     node 'backup-x.foo.org.nz' {
        include ntp_service
        include sudo
        include user
        package { 'vim': ensure => present }
     }

     node 'app-x.foo.org.nz' {
        include ntp_service
        include sudo
        include user
        package { 'vim': ensure => present }
     }

     node 'mgmt-x.foo.org.nz' {
        include ntp_service
        include sudo
        include user
        package { 'vim': ensure => present }
     }


## Screenshots
![image](https://user-images.githubusercontent.com/83617997/223856845-d86abc7b-f0ad-407c-8f56-b0922fc781a2.png)
