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

## Commands used on Application Server for Configuring Puppet Agent

- Installation of puppet-agent

` sudo apt update `

` sudo apt install wget `

` curl -O https://apt.puppet.com/puppet6-release-bionic.deb `

` sudo apt install ./puppet6-release-bionic.deb `

` sudo apt update `

` sudo apt install  puppet-agent `

- Edit hosts file

` sudo vim /etc/hosts `

![application-hosts-file](https://user-images.githubusercontent.com/83618008/223327426-0a08b341-b008-4992-aaad-e05999e920da.png)

- Edit the puppet configuration file

` sudo vim /etc/puppetlabs/puppet/puppet.conf

- Start and enable puppet

` sudo systemctl start puppet `

` sudo systemctl enable puppet `

- Request cert from Management server

` sudo /opt/puppetlabs/bin/puppet agent --test `

- Accept certificate on the Management server console

` sudo /opt/puppetlabs/bin/puppetserver ca sign --certname app-x.foo.org.nz `

## Screenshots of Application Server Configuration

- Configuration file

![application-server-puppet-conf-file](https://user-images.githubusercontent.com/83618008/223329802-1c137a65-fd8e-47ce-a183-8da70250ec61.png)

- Application hosts file

![application-hosts-file](https://user-images.githubusercontent.com/83618008/223329889-fd7fb264-1d27-4135-8e53-a72986311ba8.png)

- Configuration success

![application-server-success](https://user-images.githubusercontent.com/83618008/223330011-fe3ba8ce-228c-44c9-890b-1610148eece0.png)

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

- Making a module to make sure all nodes have up to date dependency updates once a day

![update-module](https://user-images.githubusercontent.com/83618008/223386145-8ddd2b3c-a86b-46c3-8087-4d00d5fb4136.png)





