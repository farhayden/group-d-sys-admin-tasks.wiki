# Job Description

Hi,

#Ticket 11:
Carry out the tasks in lab 04.1 to create and apply a Puppet module that installs and manages Maria DB on your db server.
Note that this module should serve as an example for most of the Puppet modules that you will create from now on.

Manager

## Servers Involved

` Management ` , ` Database `

## Team Member

` Francis Hayden (HAYDEFA1) `

## Commands Performed

- make these directories and files on the ` Management ` server

mariadb

mariadb/files/50-server.cnf

mariadb/manifests/init.pp

mariadb/manifests/install.pp

mariadb/manifests/config.pp

mariadb/manifests/service.pp

mariadb/templates

- Paste the code from ` Lab 4.1 (section 2) ` into the ` install.pp ` file

` sudo vim install.pp `

![image](https://user-images.githubusercontent.com/83618008/224573500-9a7f66e2-7a4e-452a-9c85-0ad6abfdf72b.png)

- Paste the code from ` Lab 4.1 (section 3) ` into the ` config.pp ` file

` sudo vim config.pp `

![image](https://user-images.githubusercontent.com/83618008/224573579-6dfd92e8-bcc0-410a-b3ed-7e759acdd90b.png)

- Paste the code from ` Lab 4.1 (section 4) ` into the ` manifests/service.pp ` file

` sudo vim service.pp `

![image](https://user-images.githubusercontent.com/83618008/224573680-11c0665a-2323-4cb5-8c0e-bd14e9c03f89.png)

- Paste the code from ` Lab 4.1 (section 5) ` into the ` manifests/init.pp ` file 

` sudo vim init.pp `

![image](https://user-images.githubusercontent.com/83618008/224574744-f8d65761-b388-411e-bb98-9114da68eed8.png)

- Edit the ` site.pp ` file in the  ` /etc/puppetlabs/code/environments/production/manifests/ ` directory and ` insert ` the ` include mariadb ` in the database node section of the file pictured bellow

![image](https://user-images.githubusercontent.com/83618008/224573900-cac6af73-f251-4956-ab82-1536be876f3a.png)

- Log into ` Database ` server and test

` sudo /opt/puppetlabs/bin/puppet agent --test `

![image](https://user-images.githubusercontent.com/83618008/224574861-8b80f912-b5cc-43a3-b56a-190fc29bc277.png)






