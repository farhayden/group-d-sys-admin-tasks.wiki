# Job Description

Hi Team,

I need you to quickly create the following accounts for our new students and staff:

- Create 25 standard user accounts on each of your servers.

- 10 Staff accounts with ` sudo ` permission.

- 6 user accounts on your owncloud for each group (Group A-G).

NOTE: All accounts must be consistent and have the same default password and the users must be able to change passwords at first login.

PLEASE I NEED ALL THESE READY BY 5 PM ON WEDNESDAY! (7th June 2023)

Thanks for your help guys!

IT Manager.

## Team Members

- Gregory Seal (SEALGP1)

- Francis Hayden (HAYDEFA1)

# Sub-Ticket #560 Create scripts to add standard and staff users

## Job Description

---SUB-TICKET---

Hi Group-d,
 

We have been tasked by the IT manager to create 25 standard users and 10 staff users on each of our servers. 

- Write a script for creating the 25 standard users.

- Write a script for creating the 10 staff users.

- Run both scripts on the (Application, Database, Backup and Management) servers.

Please note:

- The staff users require sudo privileges.

- All users must be prompted for a new password after thier first login.

Thanks,

Francis

## Servers Involved

- ` Application `
- ` Backup `
- ` Database `
- ` Management `

## Team Members

- Francis Hayden (HAYDEFA1)

## Scripts

- Script to create 25 standard users

![standard-user-script](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83618008/5380b364-f516-4335-8698-8d9fdb4fa7ce)

- Script to create 10 staff users with sudo privileges

![staff-creation-script](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83618008/549b6ee0-936f-4fb7-bc55-055e4f45e419)

## Screenshots

- Run ` create_std_user.sh ` script and display new standard users with ` cat /etc/passwd ` on the Application server

![std-user-creation-App-server](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83618008/639bf8d0-cedc-44fd-baab-6a6b7bc02053)

- Run ` create_staff_user.sh ` script and display new staff users with ` cat /etc/passwd ` on the Application server

![staff-user-creation-App-server](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83618008/08c7ef65-3fcf-4c9a-80c1-0226feba66c7)

- Run ` create_std_user.sh ` script and display new standard users with ` cat /etc/passwd ` on the Backup server

![user-create-Backup-Server](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83618008/00517508-4460-4265-9cf0-1108ab4ad51e)

- Run ` create_staff_user.sh ` script and display new staff users with ` cat /etc/passwd ` on the Backup server

![staff-user-creation-Backup-Server](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83618008/26748325-2d15-49a9-8cf2-e75a845ab7cf)

- Run ` create_std_user.sh ` script and display new standard users with ` cat /etc/passwd ` on the Database server

![user-creation-Database-Server](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83618008/e89df9ef-7888-43c5-a416-a7a9a5122817)

- Run ` create_staff_user.sh ` script and display new staff users with ` cat /etc/passwd ` on the Database server

![staff-user-creation-Database-Server](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83618008/51e7368c-aa5d-4b39-b9c5-1cd4371d634a)

- Run ` create_std_user.sh ` script and display new standard users with ` cat /etc/passwd ` on the Management server

![create-user-Management-server](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83618008/477a9214-b644-480f-bded-164fcc761c95)

- Run ` create_staff_user.sh ` script and display new staff users with ` cat /etc/passwd ` on the Management server

![staff-user-creation-Database-Server](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83618008/d5e3ab2d-b353-4ad0-ad75-6590ed4cb4e8)

- Add user creation scripts to ` rsync ` backups to the ` Storage ` server from the ` Application ` server

![rsync-backup-scripts-App-server](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83618008/0380a649-b98a-4b0c-b462-91edaf947e33)

- Add user creation scripts to ` rsync ` backups to the ` Storage ` server from the ` Backup ` server

![rsync-user-create-scripts-backup-server](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83618008/8cf8c773-124d-4815-840b-18df9d6d7dd0)

- Add user creation scripts to ` rsync ` backups to the ` Storage ` server from the ` Database ` server

![rsync-backup-scripts-Database-server](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83618008/dea43019-124e-4262-812d-023ae592abed)

- Add user creation scripts to ` rsync ` backups to the ` Storage ` server from the ` Management ` server

![rsync-mgmt-user-create-scripts](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83618008/1455c701-3693-4177-af53-31c6ed2ccd15)

# Sub-Ticket #561 Create 6 owncloud users for each of the groups A through G

## Job Description

Hi Group-d,

The Manager has tasked us with creating 6 users for each of the groups A through G.

This could be achieved through the means of a script to automate the creation of the users and assigning them to groups instead of using Owncloud's GUI.

Please note:

The accounts require to have the defualt password as specified by the IT Manager.

Thanks,

Group-d

## Team Members

- Gregory Seal (SEALGP1)

## Process

## Application Server

Added a script to automate adding users to ownclowd

**File added: /var/www/owncloud/createUsers.sh**

     #!/bin/bash
     
     export OC_PASS="password@oe22023"
     
     for x in {A..G}
     do
             for i in {1..6}
             do
                     echo G$x-user$i
                     sudo -Eu www-data ./occ user:add --password-from-env  --display-name="g$x-user-$i"   --group="$x" g$x-user-$i
             done
     done

Script was run with the following output:

![success](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/375f7f13-fa16-497b-a9bd-055ba9f22b9a)

Users successfully added to owncloud

![new-users](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/08dd80f2-fc69-4fb3-aab7-3ca82f7d986d)


