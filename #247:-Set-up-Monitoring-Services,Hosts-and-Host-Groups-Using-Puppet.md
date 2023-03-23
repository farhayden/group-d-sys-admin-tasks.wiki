## Job Description

Hi,

#Ticket 13
Hi, 
It's time to get back to configuring Nagios monitoring on our mgmt servers.
Start by reading the Lab05.2-notes document on MS teams, then carry out the tasks in the Lab05.2-monitoring-services document.
If you need to reach me, the best way is to message me on the MS teams.

Manager

## Team Members

- Greg Seal (SEALGP1)
- Francis Hayden (HAYDEFA1)

# SubTicket #254 Create Nagios Hosts

## Team Members

- Greg Seal (SEALGP1)

## Job Description

Set up application, backup and management servers as Nagios hosts

**1) Create hosts**

Last week we set up a nagios host for our db server. Start by creating similar host entries for your other three servers
in the same way. Note that your Nagios instance monitors its localhost as part of its default configuration. You may
want to remove that eventually, but for the time being it’s a useful example, so leave it in place. 

## File contents
### /etc/puppetlabs/code/modules/nagios/manifests/config.pp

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
        nagios_host { "app-x.foo.org.nz":
                target => "/etc/nagios3/conf.d/ppt_hosts.cfg",
                alias => "app",
                check_period => "24x7",
                max_check_attempts => 3,
                check_command => "check-host-alive",
                notification_interval => 30,
                notification_period => "24x7",
                notification_options => "d,u,r",
                mode => "0444",
        }
        nagios_host { "backup-x.foo.org.nz":
                target => "/etc/nagios3/conf.d/ppt_hosts.cfg",
                alias => "backup",
                check_period => "24x7",
                max_check_attempts => 3,
                check_command => "check-host-alive",
                notification_interval => 30,
                notification_period => "24x7",
                notification_options => "d,u,r",
                mode => "0444",
        }
        nagios_host { "mgmt-agent.foo.org.nz":
                target => "/etc/nagios3/conf.d/ppt_hosts.cfg",
                alias => "mgmt-agent",
                check_period => "24x7",
                max_check_attempts => 3,
                check_command => "check-host-alive",
                notification_interval => 30,
                notification_period => "24x7",
                notification_options => "d,u,r",
                mode => "0444",
        }
     }

![image](https://user-images.githubusercontent.com/83617997/227045492-46ff477d-1303-4ff8-bdbd-631d87cad7ab.png)

# SubTicket #255 Create Nagios Host Groups

## Team Members

- Francis Hayden (HAYDEFA1)

## Job Description

Set hosts groups for Nagios hosts

**2) Host Groups**

Ultimately we want to monitor services, but those services may run on multiple hosts. Ssh is an example of this. We’d
like to handle all the hosts running ssh services in one go. We do this by creating a host group, then set up our ssh
service monitoring to look at all the hosts in the appropriate group. Create a host group for our ssh servers by adding
the following to the config class:

     nagios_hostgroup {"my-ssh-servers":
          target => "/etc/nagios3/conf.d/ppt_hostgroups.cfg",
          mode => "0444",
          alias => ’My SSH servers’,
          members => "mgmt-agent.foo.org.nz, db-x.foo.org.nz, app-x.foo.org.nz, backup-x.foo.org.nz, <et al.>",
     }

     nagios_hostgroup {"my-db-servers":
           target => "/etc/nagios3/conf.d/ppt_hostgroups.cfg",
           mode => "0444",
           alias => "My DB servers",
           members => "db-x.foo.org.nz, <et al.>",
     }

## File contents
### /etc/puppetlabs/code/modules/nagios/manifests/config.pp

![image](https://user-images.githubusercontent.com/83618008/227098813-7f298b2e-b1c0-4b08-a19f-ad69905d56d5.png)
![image](https://user-images.githubusercontent.com/83618008/227101632-0022d625-298e-45a9-971f-329b5e5e8b77.png)

# SubTicket #256 Create Nagios Services

## Team Members

- Francis Hayden (HAYDEFA1)

## Job Description

Define services to be monitored by Nagios

**3) Services**

Finally we will define services that we want to monitor. Nagios checks those services by trying to connect to them over
the network to see if they respond properly. First, define a service to check ssh. (Again, this replaces an existing one,
but it’s a good example.)

     nagios_service {"ssh":
          service_description => "ssh servers",
          hostgroup_name => "my-ssh-servers",
          target => "/etc/nagios3/conf.d/ppt_services.cfg",
          check_command => "check_ssh",
          max_check_attempts => 3,
          retry_check_interval => 1,
          normal_check_interval => 5,
          check_period => "24x7",
          notification_interval => 30,
          notification_period => "24x7",
          notification_options => "w,u,c",
          contact_groups => "admins",
     }

     nagios_service {"mariadb":
                service_description => "db servers",
                hostgroup_name => "my-db-servers",
                target => "/etc/nagios3/conf.d/ppt_services.cfg",
                check_command => "check_mysql",
                max_check_attempts => 3,
                retry_check_interval => 1,
                normal_check_interval => 5,
                check_period => "24x7",
                notification_interval => 30,
                notification_period => "24x7",
                notification_options => "w,u,c",
                contact_groups => "admins",
      }

Once this is done, define a similar service for MariaDB. The relevant check command is check mysql, and of course the
host group should be the db host group you created.

![image](https://user-images.githubusercontent.com/83618008/227103904-757b3800-d392-472b-8454-b2b56fdf5034.png)

## File contents
### /etc/puppetlabs/code/modules/nagios/manifests/config.pp

## Troubleshooting
Nagios Must be restarted for new hosts to appear in web app



