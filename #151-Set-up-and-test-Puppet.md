# Job Description

Hi,

` #Ticket7 `

After today's class session and after finishing the previous ticket, do lab 2.2 (Set up and test Puppet).
The lab document is in MS teams as usual.

Cheers
Manager

## Servers Involved

- ` Management `

## Team Member

- ` Francis Hayden (HAYDEFA1) `

## Commands Used

- Checking ram (human readable format)

` free -h `

- Updating package list

` sudo apt-get update -y `

- Set up hostname resolution for servers Management and Database on Management servers' ` /etc/hosts ` file

` sudo vim /etc/hosts `

` 68.218.47.211 puppetmaster puppet `

` 68.218.47.185 puppetclient `

- Install Puppet Server on Master node (version 6)

` wget https://apt.puppetlabs.com/puppet6-release-focal.deb `

- Once download is complete, install the package by using below command

` sudo dpkg -i puppet6-release-focal.deb `

- Update the package repository

` sudo apt-get update -y `

- Check for directory ` /etc/puppetlabs/code/environments/production/manifests/ ` if it doesn't exist create it

` cd /etc `

` mkdir /puppetlabs ` continue changing to the next directory and making the next directory from there until you have the full path.

- Making the ` site.pp ` file

` sudo touch site.pp `

- Open the ` puppetserver ` file

` sudo nano /etc/default/puppetserver `

- In the ` puppetserver ` file, modify the following line to change the memory size to 1GB

` JAVA_ARGS="-Xms1g -Xmx1g -Djruby.logger.class=com.puppetlabs.jruby_utils.jruby.Slf4jLogger" `

- Restart puppetmaster

` systemctl restart puppetmaster `




## Screenshots

- Checking available ram (human readable format)

![available-ram](https://user-images.githubusercontent.com/83618008/222867927-67f7f9a7-39b4-41dd-9e1b-cedd00d6b977.png)

- Updating package list

![sudo-apt-install](https://user-images.githubusercontent.com/83618008/222557500-1f9ff59b-180a-46df-95fe-c4c1cc888488.png)

- Set up hostname resolution for servers Management and Database on Management servers' ` /etc/hosts ` file

![etc-hosts-file](https://user-images.githubusercontent.com/83618008/222932150-e4b3d974-4d43-48fc-b7aa-96c701f9d64f.png)

- ` puppetserver ` service status

![puppet-erver-status](https://user-images.githubusercontent.com/83618008/222931524-4d9c3c74-3402-40f9-bbf5-9cb3d7ea3fb0.png)

- Puppet configuration file

![puppet-conf-file](https://user-images.githubusercontent.com/83618008/222931549-eb39d021-7de2-4036-85ba-ac4db4ec690e.png)

- list ca

![list-certificates](https://user-images.githubusercontent.com/83618008/222934469-4c3095c6-0f65-445c-b952-efbcf2538f01.png)

## Problems Encountered

The original management had several issues with the ram memory allocation for the starting/restarting of puppetserver. After half a day of troubleshooting and trial and error we decided as a team to try the install on another server and it was successful after the first attempt.

We have decided to switch server roles going forward by making the ` Database ` server the ` Management ` server and vice versa. 










