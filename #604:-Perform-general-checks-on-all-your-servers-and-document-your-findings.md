# Job Description
Hi Team,

As you know today is the final day of our Operation Review. Next week we begin POSTMORTEM.
Your task today will be to perform simple security audit on your servers. 
Find out if something anything is out of place e.g., some processes running in the background, some weird files with fixed sizes, etc.  Anything!

Properly document this, and also provide snap shots or highlights of your discoveries as a response to this ticket.

Well done, Team!   Thank you for your diligence and proactiveness. See you at our postmortem meeting next week.

Cheers,

IT Manager.

## Servers Involved

- ` Application `
- ` Backup `
- ` Database `
- ` Management `

## Team Members

- Francis Hayden (HAYDEFA1)
- Gregory Seal (SEALGP1)

# Sub-Ticket #611: Perform Security Audit on Database and Application Servers

## Job Description

Perform security audit on the Application and Database servers

## Servers Involved

- ` Application `
- ` Database `

## Team Members

- Gregory Seal (SEALGP1)

## Application Server Checks

### Check logins for anything unusual

* Get date and time of previous / current logins

     ` $ last -ax `

![image](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/dd9b77ce-0361-48b0-ab8b-468a781bb01a)


* Get record of all user login activity

     ` $ lastlog `

![image](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/273453af-e2b1-40a4-9563-ccdfe8868fb5)


* Show all user account info

     ` $ cat /etc/passwd `

![image](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/65e46075-85c2-4e77-ab50-cdf780b25f13)

### Search for files over 1mb, any oddities

* Overview of hard drive / partition usage

     ` $ df -h `

![image](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/ffa007e6-22d8-437d-ba51-336e7c36b9a4)

* Show all iles over 1MB modified in late May early June

     ` $ sudo find / -size +1M -ls | grep 'May 2\|Jun' `

![image](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/64d32f13-1996-402a-9294-9036da4133f7)

* Browse folders for anything obvious that is large

     ` $ ncdu / `

![image](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/ec90be09-aeee-4ea8-9e8f-d35664ae8fc0)

* Browse owncloud user data

     ` $ ncdu /var/www/owncloud/data/ `

![image](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/0d0d8c0f-e52e-44f7-9236-c8867239c9b3)

### Search files added in the past week, any oddities

* Show files modified in the past 7 days

     ` $ find / -mtime -7 -ls `

### Check processes running, any oddities

*  Show all process details, look for zombie processes, processes running etc

     ` $ top `

![image](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/d9118686-8ef6-419b-9a61-70e12466abe0)

### Check for newly installed packages

* Show dpkg log entries for installed packages from May or June this year

     ` $ grep " install " /var/log/dpkg.log | grep "2023-06\|2023-05" `

![image](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/7f5462ae-7a5a-473c-8075-3facf9bbf69b)

### Check for zombie processes

* Look for present zombie processes if not already discovered

     ` $ ps axo stat,ppid,pid,comm | grep -w defunct `

![image](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/d929a58f-693c-48d5-9f93-f790ffeaef20)

### Check that cronjobs are still active

* Look in crontab file to make sure everything is in order

     ` crontab -l `

![image](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/b25aa578-3028-4bc4-9347-c62ace2cccb4)

## Database Server Checks

### Check logins for anything unusual

* Get date and time of previous / current logins

     ` $ last -ax `

![image](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/acbb97c3-d1b4-49e2-a976-b4b3940b3553)

* Get record of all user login activity

     ` $ lastlog `

![image](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/4c53eaa8-e82a-45c6-a45f-89851e951ece)

* Show all user account info

     ` $ cat /etc/passwd `

![image](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/4522f802-d23c-4825-ab92-d6f80e5078cb)

### Search for files over 1mb, any oddities

* Overview of hard drive / partition usage

     ` $ df -h `

![image](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/e9d5ac41-b6c1-41a7-9040-99b63b019d21)

* Show all iles over 10MB modified in late May early June

     ` $ sudo find / -size +10M -ls | grep 'May 2\|Jun' `

![image](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/ff033f64-be47-4b1e-9257-3fc4558d406b)

* Browse folders for anything obvious that is large

     ` $ ncdu / `

![image](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/262934f1-34c9-4ffe-97bd-44ab9830e565)

### Search files added in the past week, any oddities

* Show files modified in the past 7 days

     ` $ find / -mtime -7 -ls `

### Check processes running, any oddities

*  Show all process details, look for zombie processes, processes running etc

     ` $ top `

![image](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/cf426219-b6e4-4ddb-8075-0a6f5dcb08b2)

### Check for newly installed packages

* Show dpkg log entries for installed packages from May or June this year

     ` grep " install " /var/log/dpkg.log | grep "2023-06\|2023-05" `

![image](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/f8b84ff6-162c-4e80-8c41-07aa43339a71)

### Check for zombie processes

* Look for present zombie processes if not already discovered

     ` ps axo stat,ppid,pid,comm | grep -w defunct `

![image](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/26cbe605-eb4e-485a-b5ef-5448490851c7)

### Check that cronjobs are still active

* Look in crontab file to make sure everything is in order

     ` crontab -l `

![image](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/bdfc4971-a8ea-4411-b47c-a6bbb32fcff8)

# Sub-Ticket #612: Perform Security Audit on Management and Backup Servers

## Job Description

Perform security audit on the Management and Backup servers

## Servers Involved

- ` Management `
- ` Backup `

## Team Members

- Francis Hayden (HAYDEFA1)

## Management Server Checks

### Check logins for anything unusual

* Get date and time of previous / current logins

     ` $ last -ax `

* Get record of all user login activity

     ` $ lastlog `

* Show all user account info

     ` $ cat /etc/passwd `

### Search for files over 1mb, any oddities

* Overview of hard drive / partition usage

     ` $ df -h `

* Show all iles over 1MB modified in late May early June

     ` $ sudo find / -size +1M -ls | grep 'May 2\|Jun' `

* Browse folders for anything obvious that is large

     ` $ ncdu / `

### Search files added in the past week, any oddities

* Show files modified in the past 7 days

     ` $ find / -mtime -7 -ls `

### Check processes running, any oddities

*  Show all process details

     ` $ top `

### Check for newly installed packages

* Show dpkg log entries for installed packages from May or June this year

     ` grep " install " /var/log/dpkg.log | grep "2023-06\|2023-05" `

### Check for zombie processes

* Look for present zombie processes if not already discovered

     ` ps axo stat,ppid,pid,comm | grep -w defunct `

### Check that cronjobs are still active

* Look in crontab file to make sure everything is in order

     ` crontab -l `

## Backup Server Checks

### Check logins for anything unusual

* Get date and time of previous / current logins

     ` $ last -ax `

* Get record of all user login activity

     ` $ lastlog `

* Show all user account info

     ` $ cat /etc/passwd `

### Search for files over 1mb, any oddities

* Overview of hard drive / partition usage

     ` $ df -h `

* Show all iles over 1MB modified in late May early June

     ` $ sudo find / -size +1M -ls | grep 'May 2\|Jun' `

* Browse folders for anything obvious that is large

     ` $ ncdu / `

### Search files added in the past week, any oddities

* Show files modified in the past 7 days

     ` $ find / -mtime -7 -ls `

### Check processes running, any oddities

*  Show all process details

     ` $ top `

### Check for newly installed packages

* Show dpkg log entries for installed packages from May or June this year

     ` grep " install " /var/log/dpkg.log | grep "2023-06\|2023-05" `

### Check for zombie processes

* Look for present zombie processes if not already discovered

     ` ps axo stat,ppid,pid,comm | grep -w defunct `

### Check that cronjobs are still active

* Look in crontab file to make sure everything is in order

     ` crontab -l `
