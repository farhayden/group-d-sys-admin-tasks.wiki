# Job Description

Hi, 

#Ticket 10

Get puppet agents running on your remaining Linux hosts, create node resources for them, and start creating modules for the resources that they have in common. Don’t forget that the management server should also be an agent.
Soon we will configure our Puppet agents to run as daemons, but for the time being it’s helpful to
invoke the agents manually so that we can observe the process and troubleshoot it if necessary.

Manager

## Servers Involved

- ` Management `, ` Application `, ` Backup `

## Team Member

- ` Francis Hayden (HAYDEFA1) `

## Commands used on Management Server for adding a Puppet Agent to it

- Checking ram (human readable format)

` free -h `

- Updating package list

-Install Puppet Agent

` sudo apt install puppet-agent `

- Clear the Cache

` sudo sync && sudo echo 3 | sudo tee /proc/sys/vm/drop_caches `

- Edit the puppet.conf file and add these fields 

` sudo vim /etc/puppetlabs/puppet/puppet.conf `

![puppet-conf](https://user-images.githubusercontent.com/83618008/223324632-553f1ef2-b862-4a55-b387-025bc9869dda.png)

- Edit the hosts file to add the puppet-agent DNS to the same IP as the puppetserver

` sudo vim /etc/hosts `

![add-another-node-to-same-network-address](https://user-images.githubusercontent.com/83618008/223325443-0b3dd9c8-7bdf-4b0b-b3f2-0713901a1c3d.png)

## Screenshots of Management Server Puppet Agent Config

- Cert request and sign 

![cert-signing](https://user-images.githubusercontent.com/83618008/223325897-0083e62c-7182-49df-9c1b-8bfbf5aa41f7.png)

- Checking if configuration was successful

![checking-success](https://user-images.githubusercontent.com/83618008/223326089-4dfbc649-88c9-4da4-90c4-cd5f075228c9.png)




