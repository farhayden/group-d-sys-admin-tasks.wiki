## Job Description

Hi,

Today, start by reading the lab 6.2 notes document on  Teams. 
This adds a bit more explanation about the tasks you did in the last lab. Then do the tasks in lab 6.2 to set up more detailed monitoring of your servers.
This lab steps ups the complexity a bit, so just go slowly and think before you act at each step.

Manager

## Servers Involved

- ` Management `
- ` Backup `
- ` Application `
- ` Database `

## Team Members

- Gregory Seal (SEALGP1)
- Francis Hayden (HAYDEFA1)

# Sub-Ticket #282: Install the NPRE Server

## Job Description

Carry out these tasks on your db server. Once you have this sorted and have completed the setup in your mgmt server
described below, go back and repeat the process for your app and backup servers.

To run NRPE checks on a host, we must first install the nagios-nrpe-server package. This will install the nagios-nrpe-server service which runs under the user and group nagios.

## Team Member Assigned

- Francis Hayden (HAYDEFA1)

## Troubleshooting

### Database server

`sudo apt-get install nagios-nrpe-server `

![apt-install-nagios-npre-server-database-host](https://user-images.githubusercontent.com/83618008/228683958-d0544891-4dcf-4197-9849-74b71ae55449.png)

### Backup server

![apt-install-nagios-nrpe-server-backup-host](https://user-images.githubusercontent.com/83618008/228702004-b5556616-da32-4276-b409-f9b6514f3348.png)

### Application server

![apt-install-nagios-nrpe-server-application-host](https://user-images.githubusercontent.com/83618008/228702585-d9baf955-85af-4944-9600-544bdb469cec.png)

# Sub-Ticket #283: NPRE Server Configuration

## Job Description

2 NRPE Server configuration

The NRPE service is configured primarily with the file /etc/nagios/nrpe.cfg. There are two things we need to
accomplish with this configuration.

First, we need to configure the NRPE service so that it will accept requests to perform checks from the management
servers. The NRPE service will ignore requests from any host that is not explicitly allowed to request checks. Edit the
allowed hosts to accept requests from your server, e.g.:

allowed_hosts=mgmt.foo.org.nz

Now we need to configure the NRPE server to perform the disk check. For security reasons, NRPE will only perform the
checks it has been explicitly configured to do. There are some example ones in the nagios.cfg file, including one that is very close to what we want. Look for the line that reads:

` command[check_hda1]=/usr/lib/nagios/plugins/check_disk -w 20% -c 10% -p /dev/hda1 `

This defines a command called check hda that checks the device /dev/hda1 and issues a warning when only 20% of it's
space remains free and a critical alert when only 10% remains free.

The only problem is that our systems don't have a
dev/hda1 device. We can use the df command to see what device we do have mounted to provide the root filesystem
and change that argument in this file. We probably want to change the command's name as well.

Once these changes are done, it is necessary to restart nagios-nrpe-server so that they will take effect.

## Team Member Assigned

- Francis Hayden (HAYDEFA1)

## Troubleshooting

### Database Server

- Edit the ` npre.cfg ` file at  `/etc/nagios/nrpe.cfg `

- Add ` mgmt ` internal ip to the ` allowed_hosts `

![add-allowed-hosts-to-the-config-file](https://user-images.githubusercontent.com/83618008/228688424-ff106276-a4b1-4350-a07a-958d9c484205.png)

- Add command to the commands section

![add-command-to-the-npre-cfg-file](https://user-images.githubusercontent.com/83618008/228688490-e75a552b-e737-4bb0-ad74-7cf162a93518.png)

- ` nagios-nrpe-server ` system status before the restart

![before-restart](https://user-images.githubusercontent.com/83618008/228688701-6a878117-59da-4bce-859b-c20cc148558e.png)

- ` nagios-nrpe-server ` system status after the restart (notice the ` mgmt ` server's ip is now applied to allowed_hosts)

![after-restart](https://user-images.githubusercontent.com/83618008/228689013-224f1adf-d95f-4c26-8b97-b440f6219a1c.png)

- Perform the ` df ` command

![df-command-database-host](https://user-images.githubusercontent.com/83618008/228707535-90076b32-f506-4331-adcf-5c5722a7846f.png)

- Change the ` hda1 ` command

![change-check-hda1-command](https://user-images.githubusercontent.com/83618008/228708158-bcc023c8-f4b9-4e1c-839a-dccb7e5f3fb1.png)

- perform another ` sudo systemctl restart nagios-nrpe-server ` command

### Backup Server

- Edit the ` npre.cfg ` file at  `/etc/nagios/nrpe.cfg `

- Add ` mgmt ` internal ip to the ` allowed_hosts `

![add-mgmt-to-allowed-hosts-Backup-host](https://user-images.githubusercontent.com/83618008/228709789-a8b2f5ea-4ef4-412b-99c3-92fafb3769be.png)

- Add ` check_disk ` command to the `/etc/nagios/nrpe.cfg ` file's command section

![add-command-to-the-npre-cfg-file](https://user-images.githubusercontent.com/83618008/228710232-2c9bf994-bd71-4535-b875-6f014a8634bd.png)


- ` nagios-nrpe-server ` system status before the restart

![status-before-restart-backup-host](https://user-images.githubusercontent.com/83618008/228709999-ab273dac-31ad-4049-93b8-ec2d13341a20.png)

- ` nagios-nrpe-server ` system status after the restart (notice the ` mgmt ` server's ip is now applied to allowed_hosts)

![status-after-restart-backup-host](https://user-images.githubusercontent.com/83618008/228710026-1f346704-f345-474c-9628-9e52c2e80a59.png)

- Perform the ` df ` command

![perform-df-command-on-the-Backup-host](https://user-images.githubusercontent.com/83618008/228710053-7293970d-6d47-46f6-84f6-b15793e33b30.png)

- Change the ` hda1 ` command in the `/etc/nagios/nrpe.cfg ` file's command section

![change-hda1-command-back-up-host](https://user-images.githubusercontent.com/83618008/228712176-1ffffbda-f92b-4a3a-94b5-31e5092a5418.png)

- perform another ` sudo systemctl restart nagios-nrpe-server ` command

### Application Server

- Edit the ` npre.cfg ` file at  `/etc/nagios/nrpe.cfg `

- Add ` mgmt ` internal ip to the ` allowed_hosts `

![add-mgmt-to-allowed-hosts-application-host](https://user-images.githubusercontent.com/83618008/228712304-9706ad5b-4155-4863-a84b-bc845c0b21a0.png)

- Add ` check_disk ` command to the `/etc/nagios/nrpe.cfg ` file's command section

![add-check-disk-command-to-Backup-host](https://user-images.githubusercontent.com/83618008/228712459-41c17b21-d3be-453e-af80-0586ec57aee6.png)

- ` nagios-nrpe-server ` system status before the restart

![check-status-before-restart-application-host](https://user-images.githubusercontent.com/83618008/228712663-6a383f88-e8af-4771-9f3c-261325e36d4c.png)

- ` nagios-nrpe-server ` system status after the restart (notice the ` mgmt ` server's ip is now applied to allowed_hosts)

![status-after-restart-application-host](https://user-images.githubusercontent.com/83618008/228712712-deae76b4-1ffa-4805-98f7-52d5915b3afc.png)

- Perform the ` df ` command

![df-command-application-host](https://user-images.githubusercontent.com/83618008/228713244-7a663064-97d7-4509-893c-3b354adca1a6.png)

- Change the ` hda1 ` command in the `/etc/nagios/nrpe.cfg ` file's command section

![change-hda1-command-application-host](https://user-images.githubusercontent.com/83618008/228713350-d0705a77-9ac8-4412-b930-4ae0e0c6ab83.png)

- perform another ` sudo systemctl restart nagios-nrpe-server ` command

# Sub-Ticket #284: Nagios Server Configuration

## Job Description

3 Nagios Server Configuration

Now that our remote server is ready, we can con gure the check in Nagios on the management server.

First, Our base Nagios installation does not support performing remote checks with NRPE.We need to add that capability by installing the nagios-nrpe-plugin package.

Next, create a new hostgroup with a name like \Remote Disks". Place your db-x.foo.org.nz host in this new host-group.

Next, create a new service that performs the disk check via NRPE. The command to do this is check nrpe 1arg!check hd.
This command is defined in the file /etc/nagios-plugins/config/check nrpe.cfg. The single argument, check hd, is
the name of the command we set up in the nrpe.cfg file on the remote system. You may have named yours something
different.

## Team Member Assigned
- Greg Seal ` SEALGP1 `

## Commands Used
Install nagios-nrpe-plugin

 ` sudo apt-get install nagios-nrpe-plugin `

![image](https://user-images.githubusercontent.com/83617997/228969286-25b0f67c-ac93-47cf-a188-659ec9577294.png)

## Files updated
/etc/puppetlabs/code/modules/nagios/manifests/config.pp

        nagios_hostgroup {"remote-disks":
                target => "/etc/nagios3/conf.d/ppt_hostgroups.cfg",
                mode => "0444",
                alias => "Remote Disks",
                members => "Database",
        }

        nagios_service {"nrpe":
                service_description => "nrpe servers",
                hostgroup_name => "remote-disks",
                target => "/etc/nagios3/conf.d/ppt_services.cfg",
                check_command => "check_nrpe!check_sda1",
                max_check_attempts => 3,
                retry_check_interval => 1,
                normal_check_interval => 5,
                check_period => "24x7",
                notification_interval => 30,
                notification_period => "24x7",
                notification_options => "w,u,c",
                contact_groups => "admins",
                mode => "0444",
        }

## Troubleshooting

"check_nrpe" differs from the notes which use "check_nrpe_1arg"

# Sub-Ticket #285: Follow up

## Job Description

4 Follow up

Once you have NRPE and Nagios reporting on disk space on your db server, apply the NRPE module to your app and
backups server and add them to the associated hostgroup. Then add other NRPE checks until you are satisfied that you
are monitoring the states of all your servers thoroughly.

## Files Updated
/etc/puppetlabs/code/modules/nagios/manifests/config.pp

        nagios_hostgroup {"remote-disks":
                target => "/etc/nagios3/conf.d/ppt_hostgroups.cfg",
                mode => "0444",
                alias => "Remote Disks",
                members => "Database, Backup, Application",
        }


![image](https://user-images.githubusercontent.com/83617997/228983388-d35e9743-a573-439a-be0e-3b4a19e34d41.png)
![image](https://user-images.githubusercontent.com/83617997/228983592-02f4edc2-3fd0-469a-9b9e-7057656ab55d.png)

## Team Member Assigned
- Greg Seal ` SEALGP1 `

# Sub-Ticket #328: Remote Nagios Checks with NRPE (modulated not manual install)

## Job Description

Create Puppet Module on MGMT to install and configure nagios-nrpe-server on all puppet clients

## Files Updated
/etc/puppetlabs/code/modules/nrpe/manifests/init.pp

        class nrpe {
                include nrpe::install, nrpe::config, nrpe::service
        }

/etc/puppetlabs/code/modules/nrpe/manifests/install.pp

        class nrpe::install {
                package { "nagios-nrpe-server" :
                     ensure => present,
        }

/etc/puppetlabs/code/modules/nrpe/manifests/config.pp

        class nrpe::config {
        
	        $allowed_hosts = "allowed_hosts=127.0.0.1,::1,10.2.0.8"
        	$check_sda1 = "command[check_sda1]=/usr/lib/nagios/plugins/check_disk -w 20% -c 10% -p /dev/sda1"
                $check_disk = "command[check_disk]=/usr/lib/nagios/plugins/check_disk -w 20% -c 10%"
        
        	file { "/etc/nagios/nrpe.cfg":
        		ensure => present,
        		owner => "root",
        		group => "root",
        		mode => "0444",
        		content => template("nrpe/nrpe.conf.erb"),
        		require => Class["nrpe::install"],
        		notify => Class["nrpe::service"],
        	}
        }

/etc/puppetlabs/code/modules/nrpe/manifests/service.pp

        class nrpe::service {
                service { "nagios-nrpe-server":
                        ensure => running,
                        enable => true,
			require => Class["nrpe::config"],
        }
}

/etc/puppetlabs/code/modules/nrpe/templates/nrpe.conf.erb

          #############################################################################
          #
          #  Sample NRPE Config File
          #
          #  Notes:
          #
          #  This is a sample configuration file for the NRPE daemon.  It needs to be
          #  located on the remote host that is running the NRPE daemon, not the host
          #  from which the check_nrpe client is being executed.
          #
          #  Generate by group-d puppet module
          #############################################################################
          
          
          # LOG FACILITY
          # The syslog facility that should be used for logging purposes.
          
          log_facility=daemon
          
          
          
          # LOG FILE
          # If a log file is specified in this option, nrpe will write to
          # that file instead of using syslog.
          
          #log_file=/var/log/nrpe.log
          
          
          
          # DEBUGGING OPTION
          # This option determines whether or not debugging messages are logged to the
          # syslog facility.
          # Values: 0=debugging off, 1=debugging on
          
          debug=0
          
          
          
          # PID FILE
          # The name of the file in which the NRPE daemon should write it's process ID
          # number.  The file is only written if the NRPE daemon is started by the root
          # user and is running in standalone mode.
          
          pid_file=/var/run/nagios/nrpe.pid
          
          
          
          # PORT NUMBER
          # Port number we should wait for connections on.
          # NOTE: This must be a non-privileged port (i.e. > 1024).
          # NOTE: This option is ignored if NRPE is running under either inetd or xinetd
          
          server_port=5666
          
          
          
          # SERVER ADDRESS
          # Address that nrpe should bind to in case there are more than one interface
          # and you do not want nrpe to bind on all interfaces.
          # NOTE: This option is ignored if NRPE is running under either inetd or xinetd
          
          #server_address=127.0.0.1
          
          
          
          # LISTEN QUEUE SIZE
          # Listen queue size (backlog) for serving incoming connections.
          # You may want to increase this value under high load.
          
          #listen_queue_size=5
          
          
          
          # NRPE USER
          # This determines the effective user that the NRPE daemon should run as.
          # You can either supply a username or a UID.
          #
          # NOTE: This option is ignored if NRPE is running under either inetd or xinetd
          
          nrpe_user=nagios
          
          
          
          # NRPE GROUP
          # This determines the effective group that the NRPE daemon should run as.
          # You can either supply a group name or a GID.
          #
          # NOTE: This option is ignored if NRPE is running under either inetd or xinetd
          
          nrpe_group=nagios
          
          
          
          # ALLOWED HOST ADDRESSES
          # This is an optional comma-delimited list of IP address or hostnames
          # that are allowed to talk to the NRPE daemon. Network addresses with a bit mask
          # (i.e. 192.168.1.0/24) are also supported. Hostname wildcards are not currently
          # supported.
          #
          # Note: The daemon only does rudimentary checking of the client's IP
          # address.  I would highly recommend adding entries in your /etc/hosts.allow
          # file to allow only the specified host to connect to the port
          # you are running this daemon on.
          #
          # NOTE: This option is ignored if NRPE is running under either inetd or xinetd
          
          # allowed_hosts=127.0.0.1,::1,10.2.0.8
          <%= @allowed_hosts %>
          
          
          # COMMAND ARGUMENT PROCESSING
          # This option determines whether or not the NRPE daemon will allow clients
          # to specify arguments to commands that are executed.  This option only works
          # if the daemon was configured with the --enable-command-args configure script
          # option.
          #
          # *** ENABLING THIS OPTION IS A SECURITY RISK! ***
          # Read the SECURITY file for information on some of the security implications
          # of enabling this variable.
          #
          # Values: 0=do not allow arguments, 1=allow command arguments
          
          dont_blame_nrpe=0
          
          
          
          # BASH COMMAND SUBSTITUTION
          # This option determines whether or not the NRPE daemon will allow clients
          # to specify arguments that contain bash command substitutions of the form
          # $(...).  This option only works if the daemon was configured with both
          # the --enable-command-args and --enable-bash-command-substitution configure
          # script options.
          #
          # *** ENABLING THIS OPTION IS A HIGH SECURITY RISK! ***
          # Read the SECURITY file for information on some of the security implications
          # of enabling this variable.
          #
          # Values: 0=do not allow bash command substitutions,
          #         1=allow bash command substitutions
          
          allow_bash_command_substitution=0
          
          
          
          # COMMAND PREFIX
          # This option allows you to prefix all commands with a user-defined string.
          # A space is automatically added between the specified prefix string and the
          # command line from the command definition.
          #
          # *** THIS EXAMPLE MAY POSE A POTENTIAL SECURITY RISK, SO USE WITH CAUTION! ***
          # Usage scenario:
          # Execute restricted commmands using sudo.  For this to work, you need to add
          # the nagios user to your /etc/sudoers.  An example entry for allowing
          # execution of the plugins from might be:
          #
          # nagios          ALL=(ALL) NOPASSWD: /usr/lib/nagios/plugins/
          #
          # This lets the nagios user run all commands in that directory (and only them)
          # without asking for a password.  If you do this, make sure you don't give
          # random users write access to that directory or its contents!
          
          # command_prefix=/usr/bin/sudo
          
          
          # MAX COMMANDS
          # This specifies how many children processes may be spawned at any one
          # time, essentially limiting the fork()s that occur.
          # Default (0) is set to unlimited
          # max_commands=0
          
          
          
          # COMMAND TIMEOUT
          # This specifies the maximum number of seconds that the NRPE daemon will
          # allow plugins to finish executing before killing them off.
          
          command_timeout=60
          
          
          
          # CONNECTION TIMEOUT
          # This specifies the maximum number of seconds that the NRPE daemon will
          # wait for a connection to be established before exiting. This is sometimes
          # seen where a network problem stops the SSL being established even though
          # all network sessions are connected. This causes the nrpe daemons to
          # accumulate, eating system resources. Do not set this too low.
          
          connection_timeout=300
          
          
          
          # WEAK RANDOM SEED OPTION
          # This directive allows you to use SSL even if your system does not have
          # a /dev/random or /dev/urandom (on purpose or because the necessary patches
          # were not applied). The random number generator will be seeded from a file
          # which is either a file pointed to by the environment valiable $RANDFILE
          # or $HOME/.rnd. If neither exists, the pseudo random number generator will
          # be initialized and a warning will be issued.
          # Values: 0=only seed from /dev/[u]random, 1=also seed from weak randomness
          
          #allow_weak_random_seed=1
          
          
          
          # SSL/TLS OPTIONS
          # These directives allow you to specify how to use SSL/TLS.
          
          # SSL VERSION
          # This can be any of: SSLv2 (only use SSLv2), SSLv2+ (use any version),
          #        SSLv3 (only use SSLv3), SSLv3+ (use SSLv3 or above), TLSv1 (only use
          #        TLSv1), TLSv1+ (use TLSv1 or above), TLSv1.1 (only use TLSv1.1),
          #        TLSv1.1+ (use TLSv1.1 or above), TLSv1.2 (only use TLSv1.2),
          #        TLSv1.2+ (use TLSv1.2 or above)
          # If an "or above" version is used, the best will be negotiated. So if both
          # ends are able to do TLSv1.2 and use specify SSLv2, you will get TLSv1.2.
          # If you are using openssl 1.1.0 or above, the SSLv2 options are not available.
          
          #ssl_version=SSLv2+
          
          # SSL USE ADH
          # This is for backward compatibility and is DEPRECATED. Set to 1 to enable
          # ADH or 2 to require ADH. 1 is currently the default but will be changed
          # in a later version.
          
          #ssl_use_adh=1
          
          # SSL CIPHER LIST
          # This lists which ciphers can be used. For backward compatibility, this
          # defaults to 'ssl_cipher_list=ALL:!MD5:@STRENGTH' for < OpenSSL 1.1.0,
          # and 'ssl_cipher_list=ALL:!MD5:@STRENGTH:@SECLEVEL=0' for OpenSSL 1.1.0 and
          # greater.
          
          #ssl_cipher_list=ALL:!MD5:@STRENGTH
          #ssl_cipher_list=ALL:!MD5:@STRENGTH:@SECLEVEL=0
          #ssl_cipher_list=ALL:!aNULL:!eNULL:!SSLv2:!LOW:!EXP:!RC4:!MD5:@STRENGTH
          
          # SSL Certificate and Private Key Files
          
          #ssl_cacert_file=/etc/ssl/servercerts/ca-cert.pem
          #ssl_cert_file=/etc/ssl/servercerts/nagios-cert.pem
          #ssl_privatekey_file=/etc/ssl/servercerts/nagios-key.pem
          
          # SSL USE CLIENT CERTS
          # This options determines client certificate usage.
          # Values: 0 = Don't ask for or require client certificates (default)
          #         1 = Ask for client certificates
          #         2 = Require client certificates
          
          #ssl_client_certs=0
          
          # SSL LOGGING
          # This option determines which SSL messages are send to syslog. OR values
          # together to specify multiple options.
          
          # Values: 0x00 (0)  = No additional logging (default)
          #         0x01 (1)  = Log startup SSL/TLS parameters
          #         0x02 (2)  = Log remote IP address
          #         0x04 (4)  = Log SSL/TLS version of connections
          #         0x08 (8)  = Log which cipher is being used for the connection
          #         0x10 (16) = Log if client has a certificate
          #         0x20 (32) = Log details of client's certificate if it has one
          #         -1 or 0xff or 0x2f = All of the above
          
          #ssl_logging=0x00
          
          
          
          # NASTY METACHARACTERS
          # This option allows you to override the list of characters that cannot
          # be passed to the NRPE daemon.
          
          # nasty_metachars="|`&><'\\[]{};\r\n"
          
          
          
          # COMMAND DEFINITIONS
          # Command definitions that this daemon will run.  Definitions
          # are in the following format:
          #
          # command[<command_name>]=<command_line>
          #
          # When the daemon receives a request to return the results of <command_name>
          # it will execute the command specified by the <command_line> argument.
          #
          # Unlike Nagios, the command line cannot contain macros - it must be
          # typed exactly as it should be executed.
          #
          # Note: Any plugins that are used in the command lines must reside
          # on the machine that this daemon is running on!  The examples below
          # assume that you have plugins installed in a /usr/local/nagios/libexec
          # directory.  Also note that you will have to modify the definitions below
          # to match the argument format the plugins expect.  Remember, these are
          # examples only!
          
          
          # The following examples use hardcoded command arguments...
          # This is by far the most secure method of using NRPE
          
          command[check_users]=/usr/lib/nagios/plugins/check_users -w 5 -c 10
          command[check_load]=/usr/lib/nagios/plugins/check_load -r -w .15,.10,.05 -c .30,.25,.20
          # command[check_sda1]=/usr/lib/nagios/plugins/check_disk -w 20% -c 10% -p /dev/sda1
          <%= @check_sda1 %>
          command[check_zombie_procs]=/usr/lib/nagios/plugins/check_procs -w 5 -c 10 -s Z
          command[check_total_procs]=/usr/lib/nagios/plugins/check_procs -w 150 -c 200
          # command[check_disk]=/usr/lib/nagios/plugins/check_disk -w 20% -c 10%
          <%= @check_disk %>
          
          # The following examples allow user-supplied arguments and can
          # only be used if the NRPE daemon was compiled with support for
          # command arguments *AND* the dont_blame_nrpe directive in this
          # config file is set to '1'.  This poses a potential security risk, so
          # make sure you read the SECURITY file before doing this.
          
          ### MISC SYSTEM METRICS ###
          #command[check_users]=/usr/lib/nagios/plugins/check_users $ARG1$
          #command[check_load]=/usr/lib/nagios/plugins/check_load $ARG1$
          #command[check_disk]=/usr/lib/nagios/plugins/check_disk $ARG1$
          #command[check_swap]=/usr/lib/nagios/plugins/check_swap $ARG1$
          #command[check_cpu_stats]=/usr/lib/nagios/plugins/check_cpu_stats.sh $ARG1$
          #command[check_mem]=/usr/lib/nagios/plugins/custom_check_mem -n $ARG1$
          
          ### GENERIC SERVICES ###
          #command[check_init_service]=sudo /usr/lib/nagios/plugins/check_init_service $ARG1$
          #command[check_services]=/usr/lib/nagios/plugins/check_services -p $ARG1$
          
          ### SYSTEM UPDATES ###
          #command[check_yum]=/usr/lib/nagios/plugins/check_yum
          #command[check_apt]=/usr/lib/nagios/plugins/check_apt
          
          ### PROCESSES ###
          #command[check_all_procs]=/usr/lib/nagios/plugins/custom_check_procs
          #command[check_procs]=/usr/lib/nagios/plugins/check_procs $ARG1$
          
          ### OPEN FILES ###
          #command[check_open_files]=/usr/lib/nagios/plugins/check_open_files.pl $ARG1$
          
          ### NETWORK CONNECTIONS ###
          #command[check_netstat]=/usr/lib/nagios/plugins/check_netstat.pl -p $ARG1$ $ARG2$
          
          ### ASTERISK ###
          #command[check_asterisk]=/usr/lib/nagios/plugins/check_asterisk.pl $ARG1$
          #command[check_sip]=/usr/lib/nagios/plugins/check_sip $ARG1$
          #command[check_asterisk_sip_peers]=sudo /usr/lib/nagios/plugins/check_asterisk_sip_peers.sh $ARG1$
          #command[check_asterisk_version]=/usr/lib/nagios/plugins/nagisk.pl -c version
          #command[check_asterisk_peers]=/usr/lib/nagios/plugins/nagisk.pl -c peers
          #command[check_asterisk_channels]=/usr/lib/nagios/plugins/nagisk.pl -c channels
          #command[check_asterisk_zaptel]=/usr/lib/nagios/plugins/nagisk.pl -c zaptel
          #command[check_asterisk_span]=/usr/lib/nagios/plugins/nagisk.pl -c span -s 1
          
          
          
          # INCLUDE CONFIG FILE
          # This directive allows you to include definitions from an external config file.
          
          #include=<somefile.cfg>
          
          
          
          # INCLUDE CONFIG DIRECTORY
          # This directive allows you to include definitions from config files (with a
          # .cfg extension) in one or more directories (with recursion).
          
          #include_dir=<somedirectory>
          #include_dir=<someotherdirectory>
          
          
          
          # local configuration:
          # if you'd prefer, you can instead place directives here
          
          include=/etc/nagios/nrpe_local.cfg
          
          # you can place your config snipplets into nrpe.d/
          # only snipplets ending in .cfg will get included
          
          include_dir=/etc/nagios/nrpe.d/

## Troubleshooting