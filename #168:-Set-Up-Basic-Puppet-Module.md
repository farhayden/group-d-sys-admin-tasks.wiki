# Synopsis

Hi,

#Ticket 9
Set up a basic Puppet module according to the instructions in the lab 3.1 document on MS Teams.
Note that there are a couple of tricky parts you'll have to work through. I will be available in room 202 if you have questions

Manager

## Servers Involved

- ` Management `

## Team Member

- Greg Seal ` SEALGP1 `

## Commands Used
Copy sudoers file

` sudo cp /etc/sudoers /etc/puppetlabs/code/modules/sudo/files/etc/sudoers `

## File Structure

```
 sudo
   ├── files
   ├── templates
   └── manifests
```

## File Contents added
### /etc/puppetlabs/code/modules/sudo/manifests

     class sudo {
             package { 'sudo':
                     ensure => present,
             }
             file { '/etc/sudoers':
                     owner => 'root',
                     group => 'root',
                     mode => '0440',
                     source => 'puppet:///modules/sudo/etc/sudoers',
                     require => Package['sudo'],
             }
     }

### /etc/puppetlabs/code/environments/production/manifests/site.pp

     node default {}

     node 'db-x.foo.org.nz' {
             include sudo
             package { 'vim': ensure => present }
     }
     
     node 'backup-x.foo.org.nz' {
             include sudo
             package { 'vim': ensure => present }
     }
     
     node 'app-x.foo.org.nz' {
             include sudo
             package { 'vim': ensure => present }
     }

     node 'mgmt-x.foo.org.nz' {
             include sudo
             package { 'vim': ensure => present }
     }

## Screenshots
![image](https://user-images.githubusercontent.com/83617997/223606915-54da86e9-4642-4cd5-9764-45fe5bad3c03.png)
