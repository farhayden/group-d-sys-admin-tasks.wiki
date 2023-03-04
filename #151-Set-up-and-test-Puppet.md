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

![setup-hostname-resolution](https://user-images.githubusercontent.com/83618008/222564001-0bfd8c66-82d3-4be4-9795-175463ba3d67.png)

- Install Puppet Server on Master node (version 6)

![Install-Puppet-Server-on-Master-Node](https://user-images.githubusercontent.com/83618008/222565822-1f0e6c00-f022-4aaf-8d71-1f79660c0395.png)

- Once download is complete, install the package

![install-once-downloaded](https://user-images.githubusercontent.com/83618008/222567683-d38cd327-6072-4bf2-b8e3-d2ce0a5ffca4.png)

- Update the package repository

![update-the-package-repository](https://user-images.githubusercontent.com/83618008/222568455-68509d43-077e-43cf-b54a-e5492869c8fc.png)

- Install the Puppet Server

![Install-puppet-server-1](https://user-images.githubusercontent.com/83618008/222570335-1f52c5f1-7447-4c33-a8a0-41ab216a822d.png)

![Installing-puppet-server-2](https://user-images.githubusercontent.com/83618008/222570411-6bbcace4-b421-4c56-9e27-4ce1e62484b6.png)

![Install-puppet-server-3](https://user-images.githubusercontent.com/83618008/222570519-89de5449-6e89-422a-905e-58d342a7bcf7.png)

![Install-puppet-server-4](https://user-images.githubusercontent.com/83618008/222570592-2a6a092b-5b50-4683-aa32-5819ea8c4a0c.png)

- Making the directories for the ` site.pp ` file

![making-the-directories](https://user-images.githubusercontent.com/83618008/222580041-46be38e4-422f-403e-bac7-bd6d372ccd4f.png)

- Making the ` site.pp ` file

![creating-sitepp-file](https://user-images.githubusercontent.com/83618008/222581153-98bab057-85e0-467b-aaa6-e13cc9de413a.png)

- Open the ` puppetserver ` file

![open-puppet-server-file](https://user-images.githubusercontent.com/83618008/222582787-beca6862-ae61-4018-9467-ad58bbd6181d.png)

- Edit the ` puppetserver ` file for memory allocation change size to 1gb

![change-line-in-puppetserver-file-for-1gb-memory-size](https://user-images.githubusercontent.com/83618008/222584587-6ae65263-fb02-4bb0-b625-bd2e90abed33.png)

- Restart puppetmaster


## Problems Encountered

The original management had several issues with the ram memory allocation for the starting/restarting of puppetserver. After half a day of troubleshooting and trial and error we decided as a team to try the install on another server and it was successful after the first attempt.

We have decided to switch server roles going forward by making the ` Database ` server the ` Management ` server and vice versa. 










