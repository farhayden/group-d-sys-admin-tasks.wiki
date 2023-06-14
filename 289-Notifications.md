## Job Description

Lab 7.1 - notifications

Please work through the  Lab 7.1 document on MS Team to set up Nagios notifications. Once you have notifications working you should review your checks and decide which ones you would like to send notifications.
Just a quick tip, setting up really thorough Nagios monitoring and notifications is probably the single most effective thing you can do to ensure a good result on the second assessment.

Manager

## Servers Involved

- ` Management `
- ` Backup `
- ` Application `
- ` Database `

## Team Members

- Gregory Seal (SEALGP1)
- Francis Hayden (HAYDEFA1)

# Sub-Ticket #296: Enable Nagios Notifications in our Slack Workspace

## Job Description

1 Enable Nagios notifications in our Slack workspace

I've done this for our workspace, but for completeness I'll just point out that it's a required step.

## Team Member Assigned

- Greg Seal (SEALGP1)

## Files Updated

## Screenshots

## Troubleshooting

# Sub-Ticket #297: Install Slack

## Job Description

2 Install Slack

You will need to install the Slack mobile app on your device. Log into the ID734OE2 Slack instance. If you haven't
already, set up a channel for your team. Don't spam #general with your alerts.

## Team Member Assigned

- Francis Hayden (HAYDEFA1)

## Files Updated

## Screenshots

## Troubleshooting

# Sub-Ticket #299: Set up the Slack Plugin for Nagios

## Job Description

3 Set up the Slack plugin for Nagios

Note that we're describing the steps required on our Nagios servers, but you'll need to set up one or more Puppet modules
to manage this.

1. Install the Perl modules libwww-perl libcrypt-ssleay-perl

2. Download the plugin le from https://raw.github.com/tinyspeck/services-examples/master/nagios.pl. Edit the file to set the values of $opt_domain and $opt_token as directed by the lecturer.

3. Copy the file to /usr/lib/nagios/plugins and set its permissions to 0755.

4. Create a file /etc/nagios-plugins/config/slack.cfg with the following contents (change the channel name to
your channel):

define command {
         command_name notify-service-by-slack
         command_line /usr/lib/nagios/plugins/nagios.pl -field slack_channel=#your-channel -field \
         HOSTALIAS="$HOSTNAME$" -field SERVICEDESC="$SERVICEDESC$" \
        -field SERVICESTATE="$SERVICESTATE$" -field SERVICEOUTPUT="$SERVICEOUTPUT$" \
        -field NOTIFICATIONTYPE="$NOTIFICATIONTYPE$"
}

define command {
         command_name notify-host-by-slack
         command_line /usr/lib/nagios/plugins/nagios.pl -field slack_channel=#your-channel -field \
         HOSTALIAS="$HOSTNAME$" -field HOSTSTATE="$HOSTSTATE$" \
        -field HOSTOUTPUT="$HOSTOUTPUT$" \
        -field NOTIFICATIONTYPE="$NOTIFICATIONTYPE$"
}

5. Now, for any contacts you define, you have the option of using for your host and service notification command the
commands notify-host-by-slack and notify-service-by-slack.

## Servers Involved

- Management

## Team Member Assigned

- Francis Hayden (HAYDEFA1)

## Files Updated

## Screenshots

- Install the pearl modules ` libwww-perl `

![install-libwww-perl](https://user-images.githubusercontent.com/83618008/230021531-fbb7f0da-1999-4538-a18c-187fc6710f6e.png)

- Install the pearl modules ` libcrypt-ssleay-perl `

![install-libcrypt-ssleay-perl](https://user-images.githubusercontent.com/83618008/230020710-3f4effb0-de09-4717-ae43-ef71dba3e03a.png)

- Download the ` nagios.pl ` template file from git hub
 
![step-1-wget-the-nagios-pl-file](https://user-images.githubusercontent.com/83618008/230022077-b4738901-3bc5-4890-822f-08d8c8ff46b7.png)

-  Edit the file to set the values of ` $opt domain ` and ` $opt token `

![add-opt-domain-and-opt-token](https://user-images.githubusercontent.com/83618008/230023982-d88e338f-a04e-4a53-bed7-77bb26a31075.png)

- Copy the file to ` /usr/lib/nagios/plugins ` and set its permissions to ` 0755 `

![change-permissions-on-nagios-pl-file](https://user-images.githubusercontent.com/83618008/230024780-6e885a23-7ecd-497a-8e0f-5bf3d9826b1e.png)

-  Create a file ` /etc/nagios-plugins/config/slack.cfg ` with the following contents change the channel name to your channel ` group-d `

![change-group-names](https://user-images.githubusercontent.com/83618008/230025367-ccb69716-9b1c-4923-80f0-2ef7d301cd9f.png)

## Troubleshooting

We noticed that the group names were not configured properly the ` # ` symbol was making the channel name be counted as a comment.
This made the ` -field ` flag to be commented out too.

![Annotation 2023-04-05 153504](https://user-images.githubusercontent.com/83618008/230027309-efbf65f8-c639-45cd-91e8-1af4be962d14.png)

 

# Sub-Ticket #300: Configure a Nagios Contact

## Job Description

4 Configure a Nagios contact

Now we have notification commands ready to use. To use them, we need to configure a contact. We will create a
special Slack contact to receive these notifications. Add the following contact resource to your Puppet module that
manages Nagios:

nagios_contact { 'slack':
                       target => '/etc/nagios3/conf.d/ppt_contacts.cfg',
                       alias => 'Slack',
                       service_notification_period => '24x7',
                       host_notification_period => '24x7',
                       service_notification_options => 'w,u,c,r',
                       host_notification_options => 'd,r',
                       service_notification_commands => 'notify-service-by-slack',
                       host_notification_commands => 'notify-host-by-slack',
                       email => 'root@localhost',
}

To make the contact useful we place it in a contact group. Below is an example Puppet resource for this.

nagios_contactgroup { 'slackgroup':
                          target => '/etc/nagios3/conf.d/ppt_contactgroups.cfg',
                          alias => 'Slack channel',
                          members => 'slack',
}

For any services that you wish to be notified by Slack, modify the contact groups setting to use the new slackgroup
contact group.

## Team Member Assigned

- Greg Seal (SEALGP1)

## Files Updated
### /etc/puppetlabs/code/modules/nagios/manifests/config.pp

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
                contact_groups => "admins,slackgroup",
                mode => "0444",
        }
     #Nagios Contacts
        nagios_contact { "slack":
                target => "/etc/nagios3/conf.d/ppt_contacts.cfg",
                alias => "Slack",
                service_notification_period => "24x7",
                host_notification_period => "24x7",
                service_notification_options => "w,u,c,r",
                host_notification_options => "d,r",
                service_notification_commands => "notify-service-by-slack",
                host_notification_commands => "notify-host-by-slack",
                email => "group-d",
                mode => "0444",
        }
     #Nagios Contact Groups
        nagios_contactgroup { "slackgroup":
                target => "/etc/nagios3/conf.d/ppt_contactgroups.cfg",
                alias => "Slack channel",
                members => "slack",
                mode => "0444",
        }


## Screenshots

## Troubleshooting

Remember to add "slackgroup" to any services we want to notify slack

# Sub-Ticket #301: Testing

## Job Description

5 Testing

Once everything is in place, we need to test to see if the alerts are received. One way to do this is to temporarily
reconfigure a service check so that it will trigger a critical alert under normal circumstances. For example, look at
this check command that monitors free disk space:

check_command                        check_all_disks!20%!10%

This check will fire a critical alert when the disk has 10% free space remaining. If we temporarily change that
setting to 90%, we should get an alert that can notify via Slack.

Once you have notifications working, consider which Nagios checks you would like to send notifications and configure
them to do so. Getting this working well will contribute to your success in the second assessment.

## Team Member Assigned

- Francis Hayden (HAYDEFA1)

## Files Updated

check_command check_all_disks!20%!10%


## Screenshots

![test](https://user-images.githubusercontent.com/83618008/230021843-b6c82e9f-6a0c-4a80-b868-465b646feda4.png)

## Troubleshooting

The token we used earlier may have not been saved, we added a new token which solved another of our issues and we started to recieve slack app notifications like pictured above.