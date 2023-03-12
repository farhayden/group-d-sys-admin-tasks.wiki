# Job Description

Hi,

#Ticket 11:
Carry out the tasks in lab 04.1 to create and apply a Puppet module that installs and manages Maria DB on your db server.
Note that this module should serve as an example for most of the Puppet modules that you will create from now on.

Manager

## Servers Involved

` Database `

## Team Member

` Francis Hayden (HAYDEFA1) `

## Commands Performed

- make these directories and files

mariadb

mariadb/files/50-server.cnf

mariadb/manifests/init.pp

mariadb/manifests/install.pp

mariadb/manifests/config.pp

mariadb/manifests/service.pp

mariadb/templates

- Paste the code from ` Lab 4.1 (section 2) ` into the ` install.pp ` file

` sudo vim install.pp `

![image](https://user-images.githubusercontent.com/83618008/224568936-6d8b9a99-bf13-4b0f-a496-3c5864943dc4.png)

- Paste the code from ` Lab 4.1 (section 3) ` into the ` config.pp ` file

` sudo vim config.pp `

![image](https://user-images.githubusercontent.com/83618008/224569756-7c97ca8b-67b8-45a0-a595-15f55d82eb82.png)

- Paste the code from ` Lab 4.1 (section 4) ` into the ` manifests/service.pp ` file

` sudo vim service.pp `

![image](https://user-images.githubusercontent.com/83618008/224570186-6c614ed2-58d3-4d01-856a-5ece2c7a42b9.png)

- Paste the code from ` Lab 4.1 (section 5) ` into the ` manifests/init.pp ` file 

` sudo vim init.pp `

![image](https://user-images.githubusercontent.com/83618008/224570720-a0f960dd-5068-4478-9670-e0225fef0b23.png)

- Log into Management server




