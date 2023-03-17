## Job Description

**This is a sub-ticket of #234: Ser Up Nagios with Puppet**

1.2 service class

The service class should enable the nagios3 service and ensure that it is running. When the service is running you should be able to reach its web interface by visit http://nagios3/ with a web browser. Note that this is only accessible while on the OP campus network.

To access the OP campus network remotely go to:

https://remote.op.ac.nz/

## Servers Involved

` Management `

## Team Members

- Francis Hayden (HAYDEFA1)

## Commands Run

## Screenshots

## Troubleshooting

- I made an error in the ` service.pp ` file as I named the service ` nagios ` I performed a ` sudo systemctl status nagios ` command that returned me an error stating "could not find service.nagios" that is when I realised that I needed to call the service ` nagios3 ` instead of ` nagios `
