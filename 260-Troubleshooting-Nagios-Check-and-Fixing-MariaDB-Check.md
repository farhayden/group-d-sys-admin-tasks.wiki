## Job Description

Ticket 14

Happy Monday,

If you're caught up, then your nagios server checks the MariaDB service, but the check fails.
Work through the lab 06.1 document on the MS team channel to fix this.
There's some extra explanation I would like to add to this, but it actually works better if you do the lab first,
and then read the extra notes I added to the MS teams channel.

Cheers
Manager

## Team Members

- Greg Seal (SEALGP1)
- Francis Hayden (HAYDEFA1)

## Servers Involved

- ` Management `
- ` Database `

# SubTicket #267 Check the MariaDB Service

## Job Description

1 Check the MariaDB service

It’s a good idea when troubleshooting to start with the most obvious thing. Log onto your db server and make sure that
the MariaDB service is running. If it’s not, make a note to check your Puppet configuration on your management server.
However, even when the database server is running you will find that the Nagios check still fails. The next thing to do
is to examine our Nagios configuration for performing this service check.

## Team Member Assigned

- Greg Seal (SEALGP1)

## Troubleshooting

- ` sudo systemctl status mariadb `

![Screenshot 2023-03-28 201124](https://user-images.githubusercontent.com/83618008/228157238-4adf67a8-3871-4356-8214-98e7c7dd23d6.png)

![image](https://user-images.githubusercontent.com/83617997/228158788-d02f1260-6004-44e4-b0a3-a8bb3bc77b95.png)

# SubTicket #268 Review our Configuration File

## Job Description

2 Review our configuration file

If you have been following the labs to this point, then the check for the MariaDB service is defined in /etc/nagios3/conf.d/ppt services.cfg.
Check that file for two things in particular:

1. Find the hostgroup to which the check applies;

2. See what the check command is.

Once you know what the hostgroup is, follow that thread to be sure that the database host is properly defined and that
it is a member of the right hostgroup.

Next let’s dig into what that check command does

## Team Member Assigned

- Greg Seal (SEALGP1)

## Troubleshooting

![image](https://user-images.githubusercontent.com/83617997/228159943-75691f87-24f7-490f-80bc-f8aed784da6a.png)

![image](https://user-images.githubusercontent.com/83617997/228161019-1c2b2973-417e-440d-9601-af4e2f829e9d.png)

![image](https://user-images.githubusercontent.com/83617997/228160851-44363ffb-1219-4d94-b7e8-3916b8d1efd9.png)


# SubTicket #269 Test the Check Command manually

## Job Description

3 Test the check command manually

We see that our check command is probably check mysql. That command is defined in a file in /etc/nagios-plugins/config.
Use grep on the files in that directory to see which one defines check mysql. Note that this definition shows that it
executes a command /usr/lib/nagios/plugins/check mysql, passing a host address that is automatically interpolated
by Nagios and an optional second argument. Let’s see what happens when we run the command ourselves. Simply enter
the command.

` /usr/lib/nagios/plugins/check mysql -H db-x.foo.org.nz `

Note the output and compare it to what we see on the Nagios web interface. If they match, then Nagios is correctly
reporting the results of this check. This is good, because that means we understand what is happening.

Now we need to see why that check fails.

## Team Member Involved

- Gregory Seal (SEALGP1)

## Troubleshooting
 ` grep -r "check_mysql" /etc/nagios-plugins/config`

![image](https://user-images.githubusercontent.com/83617997/228162193-4f6532b9-03a4-4c99-85b7-aba52d5d8f1a.png)

 ` /usr/lib/nagios/plugins/check_mysql -H Database `

![image](https://user-images.githubusercontent.com/83617997/228163483-7330c35c-4c66-4688-a064-13dd87c8d768.png)

# SubTicket #270 Investigate MariaDB

## Job Description

4 Investigate MariaDB

With a little help from the web we can learn that the MariaDB service doesn’t allow any connections from remote hosts
by default. So we need to see how modify our database server configuration to allow connections from our Nagios server.
Check the documentation to see how to do that and modify your Puppet module to apply the new configuration.

That’s not enough, however, because the check mysql command we are using tries to connect without a username or
password. That’s not going to work. But the same config file that defines check mysql defines another check,

` /usr/lib/nagios/plugins/check_mysql -H ’$HOSTADDRESS$’ -u ’$ARG1$’ -p ’$ARG2$’ ’$ARG3$’ `

We just need to modify our service configuration that we set up in the Nagios Puppet module. The host address variable
is populated automatically, but we need to pass in ARG1 and ARG2. We also need to set up a username and password in
MariaDB. Do that first.

Here’s a little trick, for security, we can create a database user that can only perform SELECT queries on a nonexistent
database. That’s enough for our Nagios check to succeed. To do this, log onto your database server and open a MariaDB
shell, then run the following SQL statement:

` CREATE USER ’nagios’@’mgmt-x.foo.org.nz’ IDENTIFIED BY ’mypasswd’; `

` GRANT SELECT ON nagiosdb.* to ’nagios’@’mgmt-x.foo.org.nz’ IDENTIFIED BY ’mypasswd’; `

Now try executing the check mysql command with -u nagios -p mypasswd options and check if you can connect to
mariadb.

If it fails, please login to your db server, open the /etc/mysql/mariadb.conf.d/50-server.cnf and comment out the
bind-address which was set to localhost only for enhanced security. Remember, when you installed mariadb you
asked puppet to put this file into this location. Certainly, this needed to have this corrected for remote access to
mariadb.

Before you modify the nagios service configuration in your Puppet module, verify that the check will pass by running:

` /var/lib/nagios/plugins/check mysql ` 

passing in the right values for the -H, -u, and -p options.

## Team Member Assigned

- Francis Hayden (HAYDEFA1)

## Troubleshooting

` CREATE USER ’nagios’@’mgmt.foo.org.nz’ IDENTIFIED BY ’mypasswd’; `

![Screenshot 2023-03-28 211600](https://user-images.githubusercontent.com/83618008/228401052-e0599425-3013-41d3-a0f8-61749f1ef336.png)

` GRANT SELECT ON nagiosdb.* to ’nagios’@’mgmt.foo.org.nz’ IDENTIFIED BY ’mypasswd’; `

![Screenshot 2023-03-28 211933](https://user-images.githubusercontent.com/83618008/228401127-f2435c36-77c4-44d0-84fa-3dabf708758d.png)

# SubTicket #271 Modify your Check Command

## Job Description

If everything is working to this point, then we expect that changing the check command in our Nagios service configuration
in the Puppet module will finally sort things out. We know that the command should be check mysql cmdlinecred,
but how do we pass in the username and password arguments? Like this:

check_command => ’check_mysql_cmdlinecred!nagios!mypasswd’,

assuming the our username is nagios and our password is mypasswd.

Modify your Puppet module accordingly, apply it to your management service, and verify that your Nagios check is
passing. You might have to wait few minuted to see the critical error message disappear on the nagios portal.

## Team Member Assigned

- Francis Hayden (HAYDEFA1)

## Troubleshooting

![Annotation 2023-03-29 162749](https://user-images.githubusercontent.com/83618008/228422498-698cf401-e325-41e7-ae8f-fe3e043cd31d.png)







