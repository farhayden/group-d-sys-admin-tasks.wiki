# Synopsis

Hi there,

#Ticket 10

Scenario: While troubleshooting one of the issues on your 4 servers, your team identified the root cause that the time isn't synchronized properly among all the servers which causes issues sometimes especially when configurations are to be triggered based on time. The manager has instructed your team to use a specific time server for all the servers so that they all remain in sync. This task needs to be done using Puppet. Refer to the instructions in the lab 3.2 document to complete this task.

Note that there are a couple of tricky parts you'll have to work through. Your manager will be available in room 202 if you have questions.

Ops Team Lead

**Sub-ticket is to crate the template and apply the module to all nodes**

## Servers Involved

- ` Management `

## Team Member

- Greg Seal ` SEALGP1 `

## File Contents added

To add a template to the module

### /etc/puppetlabs/code/modules/ntp_service/templates/ntp.conf.erd

     # /etc/ntp.conf, configuration for ntpd; see ntp.conf(5) for help
     
     driftfile /var/lib/ntp/ntp.drift
     
     # Enable this if you want statistics to be logged.
     #statsdir /var/log/ntpstats/
     
     statistics loopstats peerstats clockstats
     filegen loopstats file loopstats type day enable
     filegen peerstats file peerstats type day enable
     filegen clockstats file clockstats type day enable
     
     # Specify one or more NTP servers.
     
     # Use servers from the NTP Pool Project. Approved by Ubuntu Technical Board
     # on 2011-02-08 (LP: #104525). See http://www.pool.ntp.org/join.html for
     # more information.
     pool 0.ubuntu.pool.ntp.org iburst
     pool 1.ubuntu.pool.ntp.org iburst
     pool 2.ubuntu.pool.ntp.org iburst
     pool 3.ubuntu.pool.ntp.org iburst
     
     # Use Ubuntu's ntp server as a fallback.
     pool ntp.ubuntu.com
     
     # Access control configuration; see /usr/share/doc/ntp-doc/html/accopt.html for
     # details.  The web page <http://support.ntp.org/bin/view/Support/AccessRestrictions>
     # might also be helpful.
     #
     # Note that "restrict" applies to both servers and clients, so a configuration
     # that might be intended to block requests from certain clients could also end
     # up blocking replies from your own upstream servers.
     
     # By default, exchange time with everybody, but don't allow configuration.
     restrict -4 default kod notrap nomodify nopeer noquery limited
     restrict -6 default kod notrap nomodify nopeer noquery limited
     
     # allow local systems to query
     <%= @restrict %>
     
     # Local users may interrogate the ntp server more closely.
     restrict 127.0.0.1
     restrict ::1
     
     # Needed for adding pool entries
     restrict source notrap nomodify noquery
     
     # Clients from this (example!) subnet have unlimited access, but only if
     # cryptographically authenticated.
     #restrict 192.168.123.0 mask 255.255.255.0 notrust
     
     
     # If you want to provide time to your local subnet, change the next line.
     # (Again, the address is an example only.)
     broadcast 10.2.0.255
     
     # If you want to listen to time broadcasts on your local subnet, de-comment the
     # next lines.  Please do this only if you trust everybody on the network!
     #disable auth
     #broadcastclient
     
     #Changes recquired to use pps synchonisation as explained in documentation:
     #http://www.ntp.org/ntpfaq/NTP-s-config-adv.htm#AEN3918
     
     #server 127.127.8.1 mode 135 prefer    # Meinberg GPS167 with PPS
     #fudge 127.127.8.1 time1 0.0042        # relative to PPS for my hardware
     
     #server 127.127.22.1                   # ATOM(PPS)
     #fudge 127.127.22.1 flag3 1            # enable PPS API
     
     <%= @server %>
     <%= @fudge %>
     

### /etc/puppetlabs/code/environments/production/manifests/site.pp

     node default {}

     node 'db-x.foo.org.nz' {
             include ntp_service
             include sudo
             package { 'vim': ensure => present }
     }
     
     node 'backup-x.foo.org.nz' {
             include ntp_service
             include sudo
             package { 'vim': ensure => present }
     }
     
     node 'app-x.foo.org.nz' {
             include ntp_service
             include sudo
             package { 'vim': ensure => present }
     }

     node 'mgmt-x.foo.org.nz' {
             include ntp_service
             include sudo
             package { 'vim': ensure => present }
     }

## Screenshots
![image](https://user-images.githubusercontent.com/83617997/223606915-54da86e9-4642-4cd5-9764-45fe5bad3c03.png)
