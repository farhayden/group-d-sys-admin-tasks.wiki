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

* Browse owncloud user data

     ` $ ncdu /var/owncloud/data/ `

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

## Database Server Checks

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

* Browse owncloud user data

     ` $ ncdu /var/owncloud/data/ `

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

* Browse owncloud user data

     ` $ ncdu /var/owncloud/data/ `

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

* Browse owncloud user data

     ` $ ncdu /var/owncloud/data/ `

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
