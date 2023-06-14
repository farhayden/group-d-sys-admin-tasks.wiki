# Job Description

Hi Manager and Group-d,

Our Owncloud server is down:

- We have found that there is not enough space for the files that are stored on our Owncloud server.

- We have found that the management server has no free space also.

- Connection through port 80 on the application server is refused.

Thanks,

Francis, Greg, Group-d

## Servers Involved

- ` Application `
- ` Management `

## Team Members

- Gregory Seal (SEALGP1)

- Francis Hayden (HAYDEFA1)

## Troubleshooting

## Application Server

### Ports refused
We restarted Apache to make sure everything was running, but owncloud remained unresponsive.

A look at the apache error log revealed an error with permissions of an owncloud file
![php-permissions-1](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/8be5170e-c18c-4577-8229-8040eb4b625c)

further investigation showed the file (index.php) had all permissions cleared

![php-permissions-2](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/1f715770-ffe1-43fc-81ea-8028a13875c9)

we restored permissions of the file

` chmod 444 index.php `

and apache functionality was retored

![php-permissions-3](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/fbb88816-e5db-467b-8fba-395608cc66e9)

### Overloaded hard drive

A quick look at the system memory usage showed an issue with the main partition

![space usage](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/142fe265-fc3e-48c7-baef-f005bc8b0d2d)

We were able to locate files consuming space in our owncloud group-d folder using ncdu

` sudo apt install ncdu `

` ncdu /var/ `

We were able to locate and remove the intruder files using the following output:

![owncloud-documents](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/04eea929-7fd3-45d6-8488-4e1da800df23)

## Mgmt Server

### Overloaded hard drive

We could not install ncdu on management as there was not enough disk space.  Instead we searched for any files that were over 10mb in size, and looked for anomalies in the result.

` find / -size +10M -ls `

The location of the files became clear once this command was run:

![finding space usage mgmt](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/e2789ae0-ce53-418b-8a4a-cb58f0727462)

We removed the stray files and the system was restored to its normal state
