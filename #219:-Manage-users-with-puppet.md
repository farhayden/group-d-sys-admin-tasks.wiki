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

## Commands Used
Generate passwords

` sudo openssl passwd -1 `

Generate SSH key

` ssh-keygen -f ~/.ssh/[name-of-key] `

View and copy key

` sudo cat ~/.ssh/[name-of-key] `

## File Structure

```
 users
   ├── files
   ├── templates
   └── manifests
```

## File Contents added
### /etc/puppetlabs/code/modules/user/manifests/init.pp


    class user {
        user { 'sealgp1':
                ensure => present,
                comment => 'greg user account',
                gid => 'group-d',
                home => '/home/sealgp1',
                shell => '/bin/bash',
                managehome => true,
                password => '$1$FGVMdONL$68.MRHSQKW.SfyhUl4yD4.',
        }
        ssh_authorized_key { 'sealgp1_ssh':
                user => '',
                type => 'rsa',
                key => 'AAAA...GjjQfJ7',
        }
        user { 'haydefa1':
                ensure => present,
                comment => 'hayden user account',
                gid => 'group-d',
                home => '/home/haydefa1',
                shell => '/bin/bash',
                managehome => true,
                password => '$1$S7Jq71vx$S2VNCZziOvhBXVclvH.Uz1'
        }
        ssh_authorized_key { 'sealgp1_ssh':
                user => '',
                type => 'rsa',
                key => 'AAAA...GjjQfJ7',
        }
     }


### /etc/puppetlabs/code/environments/production/manifests/site.pp

    node default {}

    node 'db-x.foo.org.nz' {
        include ntp_service
        include sudo
        include user
        include mariadb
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
![image](https://user-images.githubusercontent.com/83617997/224663121-a0958476-c3cb-4bee-9bee-dbed34f8b886.png)

## Troubleshooting
Could not find a way to successfully incorporate ssh passwords, so used openssl to generate hashed passwords as an alternative
