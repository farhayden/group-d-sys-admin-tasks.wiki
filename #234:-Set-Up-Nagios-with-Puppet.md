## Job Description

Hi,

#Ticket 13

Follow the instruction for week 4.2 and set up Nagios with puppets.

Manager

## Team Members

- Greg Seal (SEALGP1)
- Francis Hayden (HAYDEFA1)


## SubTicket #241 Set up install.pp file
Set up install.pp file in the nagios/manifests Directory for Installing the nagios3 and apache2-utils Packages on the Management Server. 

1.1 Install class

It should install the nagios3 package and the apache2-utils package. Before creating the config and service file classes, include install class in the init.pp file and run puppet to install nagios. The install class should create a nagios group and a nagios user. It should install the nagios3 package.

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


### Greg
- ` #243 ` Set up the config.pp file in the /nagios/manifests Directory for the Inital Configuration of nagios3
