# Synopsis

The purpose of this sub ticket is for updating the configurations on the Management and Backup servers.

## Tasks to do:

- log into servers (Management and Backup) using new IP addresses and default log in credentials.

- This info can be found on slack.

- Servers' prompts should indicate the purpose each of them (management, database, application and backup) serve and with current machine time.

## Servers Involved

- ` Management `

- ` Backup `

## Team Member

- Francis Hayden ` HAYDEFA1 `

## Commands Used
-  The command below opens the hostname etc file name where I replaced the default hostname with the intended servers name.

` sudo vim /etc/hostname `

- In the .bashrc file on line 69 I replaced the PS1 string with the one shown below.

` PS1="\t [\u@\h \W]\\$ \[$(tput sgr0)\]" `

- Changed the time zone on the ubuntu system clock with the command below.

` sudo timedatectl set-timezone Pacific/Auckland `

## Screenshots

- ` Management ` server

![Management-server-configs](https://user-images.githubusercontent.com/83618008/222314063-e8a94f8c-b39d-4233-9bd8-0f72ea55d3dd.png)

- ` Backup ` server

![Backup-server-configs-update](https://user-images.githubusercontent.com/83618008/222314174-cf8f639e-a4d4-48f9-95d3-e831a8b0cb7a.png)

- ` Application ` server

![image](https://user-images.githubusercontent.com/83617997/222362284-c7c6f84f-7e38-4551-af6e-e4d7725ce02e.png)

- ` Database` server

![image](https://user-images.githubusercontent.com/83617997/222362384-bcbf0d84-7eca-43b5-bd40-cdabdfec4ac8.png)




