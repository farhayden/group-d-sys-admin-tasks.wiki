# Job Description

I tried to connect to owncloud at 11:50 am on the 30th of May 2023.

The webpage displayed:

This site can't be reached

68.218.47.211 took too long to respond

Try:

        - Checking the connection

        - Checking the proxy and the firewall

        - Running Windows Network Diagnostics

 ERR_CONNECTION_TIMED_OUT

I will investigate to see what the issue is.

Thanks,

Francis

## Servers Involved

- Application

## Team Members

- Francis Hayden (HAYDEFA1)

- Gregory Seal (SEALGP1)

## Troubleshooting

- I checked the owncloud website which is served from our ` Application ` server at 11:50 am May 30th, it was unresponsive.

![owncload-is-down-30-05-2023](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83618008/c026f202-e611-46e0-85de-2ae861a25219)

- I created a ticket in ` RT ` to track this task 
- I notified my team member ` Greg ` for us to tackle this issue as a team.
- I checked the owncloud configuration files at ` /etc/apache2/sites-available/owncloud.conf ` and it was ok.
- Greg checked the nagios service on the website and noticed that HTTP service was down on the ` Application ` server
- I checked that apache2 and PHP version 7.4 was installed on the Application server.
- Greg noticed that the firewall rules were not allowing ports 80 and 443 which apache2 needs access to.

![apache2-ports-down](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83618008/27a41ca4-2178-4f93-82af-6c577215a780)


- We allowed the traffic on those ports by running ` sudo ufw app info "Apache Full" ` and then restarted the apache2 service by using ` sudo systemctl restart apache2 `

![apache2-ports-up](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83618008/1e9be53d-288b-4c48-8d10-268bd92817ea)

- We checked if the owncloud server was up and running again on the website.

![owncloud-is up](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83618008/9652421c-fa46-4c19-919f-dd5239b68060)

