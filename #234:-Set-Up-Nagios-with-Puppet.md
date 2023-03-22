## Job Description

Hi,

#Ticket 13

Follow the instruction for week 4.2 and set up Nagios with puppets.

Manager

## Team Members

- Greg Seal (SEALGP1)
- Francis Hayden (HAYDEFA1)


# SubTicket #241 Set up install.pp file

## Team Members

- Greg Seal (SEALGP1)

## Job Description

Set up install.pp file in the nagios/manifests Directory for Installing the nagios3 and apache2-utils Packages on the Management Server. 

1.1 Install class

It should install the nagios3 package and the apache2-utils package. Before creating the config and service file classes, include install class in the init.pp file and run puppet to install nagios. The install class should create a nagios group and a nagios user. It should install the nagios3 package.


## File contents
### /etc/puppetlabs/code/modules/nagios/manifests/install.pp

     class nagios::install {
        package { ["nagios3", "apache2-utils"]:
                ensure => 'present',
                require => User["nagios"],
        }
        group { 'nagios':
                ensure => present,
        }
        user { 'nagios':
                ensure => present,
                comment => 'nagios user account',
                gid => 'nagios',
                shell => '/bin/false',
                require => Group['nagios']
        }
     }

### Francis
- ` #242 `  Set up service.pp file in the nagios/manifests Directory to Enable the nagios3 Service and Ensure that is Running


# SubTicket #243: Set up the config.pp

## Team Members

- Greg Seal (SEALGP1)

## Job Description

Set up config.pp file in the nagios/manifests Directory for configuring nagios3 on the Management Server. 

Create a config class to handle the following:
* Create a file resource that manages /etc/nagios3/nagios.cfg
* Create a second file resource to manage /etc/nagios3/htpasswd.users
* Nagios uses a directory, /etc/nagios3/conf.d. Create a file resource that ensures the directory is present, sets its group ownership to puppet, and its mode to 0775.
* Set up one nagios-specific resource, a nagios host



## File contents
### /etc/puppetlabs/code/modules/nagios/manifests/install.pp

     class nagios::config {
        file { "/etc/nagios3/nagios.cfg":
                ensure => present,
                require => Class["nagios::install"],
                notify => Class["nagios::service"],
        }
        file { "/etc/nagios3/conf.d":
                ensure => directory,
                mode => "0775",
                owner => "puppet",
        }
        nagios_host { "db-x.foo.org.nz":
                target => "/etc/nagios3/conf.d/ppt_hosts.cfg",
                alias => "db",
                check_period => "24x7",
                max_check_attempts => 3,
                check_command => "check-host-alive",
                notification_interval => 30,
                notification_period => "24x7",
                notification_options => "d,u,r",
                mode => "0644",
        }
     }

![image](https://user-images.githubusercontent.com/83617997/226137342-73891695-1af5-44c9-962a-f46c6f8772ed.png)

![image](https://user-images.githubusercontent.com/83617997/226137358-90a3beea-05ec-4023-b253-91eb2ca560e0.png)

## Troubleshooting
Puppet 6 does not come configures with nagios, so installation of nagios_core module is required.  To install manually use:

` puppet module install puppetlabs-nagios_core --version 1.0.3 `

More info here: [nagios_core](https://forge.puppet.com/modules/puppetlabs/nagios_core/readme)

![image](https://user-images.githubusercontent.com/83617997/226789093-685356de-6276-4a74-b9d1-dc1ddbc2311b.png)



