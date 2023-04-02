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

## Team Member Assigned

- Francis Hayden (HAYDEFA1)

## Files Updated

## Screenshots

## Troubleshooting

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

## Screenshots

## Troubleshooting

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

## Screenshots

## Troubleshooting
