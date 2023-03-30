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

## Troubleshooting