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
We were able to locate files consuming space in our owncloud group-d folder using ncdu

` sudo apt install ncdu `

` ncdu /var/ `

We were able to locate and remove the intruder files using the following output:

![owncloud-documents](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/04eea929-7fd3-45d6-8488-4e1da800df23)

## Mgmt Server

We could not install ncdu on management as there was not enough disk space.  Instead we searched for any files that were over 10mb in size, and looked for anomalies in the result.

` find / -size +10M -ls `

The location of the files became clear once this command was run:

![finding space usage mgmt](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/e2789ae0-ce53-418b-8a4a-cb58f0727462)

We removed the stray files and the system was restored to its normal state
