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

# Sub-Ticket #560 Create scripts to add standard and staff users.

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










