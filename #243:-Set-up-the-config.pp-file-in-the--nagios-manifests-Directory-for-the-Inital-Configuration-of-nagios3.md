## Job Description

**This is a sub-ticket of #234: Ser Up Nagios with Puppet**

1.3

config class Nagios requires a lot of configuration and we will be working on in over the next few weeks. We will get started today by creating a config class that includes the following: Create a file resource that manages /etc/nagios3/nagios.cfg.

You can use the default configuration file installed by the package for this. After installing you will find a copy of this file in /etc/nagios3/nagios.cfg.

Create a second file resource to manage /etc/nagios3/htpasswd.users. This file contains usernames and passwords used to log into the Nagios web interface. You will create this file with the htpasswd command, invoked in this manner: ` htpasswd -c /htpasswd.users nagiosadmin `

You will be prompted for a password which will be used with the user name nagiosadmin. You must use this user name, at least for now.

Nagios uses a directory, /etc/nagios3/conf.d. Create a file resource that ensures the directory is present, sets its group ownership to puppet, and its mode to 0775.

Finally, we will set up one nagios-specific resource, a nagios host. This will direct Nagios to monitor the status of our database server. Your nagios host resource should look like this:
```
nagios_host { "db-x.foo.org.nz":
target => "/etc/nagios3/conf.d/ppt_hosts.cfg",
alias => "db",
check_period => "24x7",
max_check_attempts => 3,
check_command => "check-host-alive",
notification_interval => 30,
notification_period => "24x7",
notification_options => "d,u,r",
mode => 0644,
}
```

## Servers Involved

` Management `

## Team Members

- Gregory Seal (SEALGP1)

## Commands Run

## ScreenShots

## Troubleshooting
