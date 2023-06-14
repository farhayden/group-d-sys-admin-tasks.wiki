## Essential Resources 

## Management 

### Applications
* Puppet Master
* Slack Plugin https://github.com/farhayden/group-d-sys-admin-tasks/wiki/%23289:-Notifications#sub-ticket-299-set-up-the-slack-plugin-for-nagios

### Files
* Puppet installation config 
* Puppet Modules 
* /etc/hosts 

### Puppet Modules 

* Ntp_service 
* Nagios 
* Nrpe 

## Backup 

### Files
* /etc/hosts 

### Puppet Modules 

* Ntp_service 
* Nrpe

## Database 

### Files
* Database data (backup data) 
* /home/group-d/db-backup.sql 
* /etc/hosts 

### Puppet Modules 

* Ntp_service 
* Nrpe 
* Mariadb

## Application 

### Applications
* Owncloud / Apache configurations  https://github.com/farhayden/group-d-sys-admin-tasks/wiki/%23341:-%23Lab9.2:-Install-and-Configure-Own-Cloud#subticket-360-owncloud-installation-step-1-configure-mysql-remote-login-and-install-mysql-server
* Php7.4 
* Mysql-server 
* Apache2 
* Firewall rules

### Files
* /etc/hosts 

### Puppet Modules 

* Ntp_service 
* Nrpe 

# Subticket #379: Restoration procedure

## Process for Restoration on MGMT server 

1. Set up group-d user

1. Install puppet server on new server https://github.com/farhayden/group-d-sys-admin-tasks/wiki/%23151:-Set-up-and-Test-Puppet

1. Copy backup files to new server 

1. Update “hosts” files on all related servers with new IP 

1. Updated hosts file on MGMT with new IP 

1. Run puppet to install necessary puppet managed packages 

1. Install any required packages not handled by puppet 

1. Implement necessary firewall settings 

## Process for Restoration on Agent servers 

1. Set up group-d user

1. Update "hosts" files on management with IP of new server

1. Update “hosts” files on all related servers with new IP 

1. Install puppet agent on new server 

1. Run puppet to install necessary puppet managed packages 

1. Install any required packages not handled by puppet 

1. Copy backup files to new server 

1. Implement necessary firewall settings 