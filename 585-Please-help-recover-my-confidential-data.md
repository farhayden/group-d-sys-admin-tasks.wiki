# Job description

Hi,

I have been having a lot of trouble accessing my account. I couldn't have access to my account the whole of yesterday ( I did not get any notice from you guys that the service would be off ). I am not particularly happy with this. Now,  I discovered I have lost some of my data. Particularly my confidential data folder, data schema, and ssh keys that I stored in my OwnCloud account you created for me. I am not sure how this happened, it could be a mistake from my end.
PLEASE HELP ME RECOVER MY DATA ASAP! PLEASE.

I have attached evidence to show you that I did have this data but now they are all gone!

## Team Members

- Francis Hayden (HAYDEFA1)
- Gregory Seal (SEALGP1)

## Correspondence with John Doe

- Opening the ticket and letting John Doe of our intention to resolve his missing files issue

![correspondence-with_John-Doe-opening ticket](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83618008/a75bc4fd-4fb0-4351-b80f-70bf459069d7)

- Resolving the ticket and informing John Doe that we have recovered his files

![resolving-John-Does-Issue-closing-the-ticket](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83618008/252d87d4-a13c-4a70-82ad-0e21ae2069c1)

## Screenshots

- Confirmation of recovered files on John Doe's Owncloud account 

![recovered-files-for-john-doe](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83618008/165f61ec-62c9-431d-be6b-addef53db01a)


## Extra Notes

For best practice we could have recovered John Doe's files by performing a database backup by running the 
restoration script which is housed on our ` group-d ` user account on the ` storage ` server. This would backup the files stored on our database by all our end users as a cronjob performs a ` mysqldump ` once a day and sends the backed up data to the ` storage ` server.

Database backup documentation reference:

https://github.com/farhayden/group-d-sys-admin-tasks/wiki/%23409:-%23Lab-11.1:-Backing-up-MySQL
