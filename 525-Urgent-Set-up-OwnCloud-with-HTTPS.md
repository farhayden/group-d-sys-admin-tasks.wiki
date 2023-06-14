# Job Description

Hi,

At the moment, our OwnCloud Web traffic is not secure, I have a big concern about this as our new users might be uploading confidential information. I will like us to encrypt the traffic between the server and the client, just to provide extra security for users accessing OwnCloud.
Please configure the OwnCloud web server to use Let's Encrypt as the certificate authority.
Please make sure you clearly document the process. Give me a shout if you have any questions.

IT Manager.

## Servers Involved

- Application

## Team Members

- Francis Hayden (HAYDEFA1)

- Gregory Seal (SEALGP1)

## Troubleshooting

- We were unable to add secure access without a registered domain name, so instead used a self-signed CA as suggested by the manager.
- Instructions followed here:

     https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-apache-in-ubuntu-18-04

## Process

### Application Server

### Create SSL Certificate

Created certificate using our public IP as the server Name

` sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/apache-selfsigned.key -out /etc/ssl/certs/apache-selfsigned.crt `

### Configure Apache to use SSL

Create File ` /etc/apache2/conf-available/ssl-params.conf `

     SSLProtocol -all +TLSv1.3 +TLSv1.2
     SSLOpenSSLConfCmd Curves X25519:secp521r1:secp384r1:prime256v1
     # Older versions
     # SSLProtocol All -SSLv2 -SSLv3 -TLSv1 -TLSv1.1
     SSLHonorCipherOrder On
     # Disable preloading HSTS for now.  You can use the commented out header line that includes
     # the "preload" directive if you understand the implications.
     # Header always set Strict-Transport-Security "max-age=63072000; includeSubDomains; preload"
     Header always set X-Frame-Options DENY
     Header always set X-Content-Type-Options nosniff
     # Requires Apache >= 2.4
     SSLCompression off
     SSLUseStapling on
     SSLStaplingCache "shmcb:logs/stapling-cache(150000)"
     # Requires Apache >= 2.4.11
     SSLSessionTickets Off

Commented out the line ` Header always set Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" ` as instructed

### Modifying the Default Apache SSL Virtual Host File

Modified file /etc/apache2/sites-available/default-ssl.conf

     <IfModule mod_ssl.c>
        <VirtualHost _default_:443>
                ServerAdmin sealgp1@student.op.ac.nz
                ServerName 68.218.47.211

                DocumentRoot /var/www/html

                ErrorLog ${APACHE_LOG_DIR}/error.log
                CustomLog ${APACHE_LOG_DIR}/access.log combined

                SSLEngine on

                SSLCertificateFile      /etc/ssl/certs/apache-selfsigned.crt
                SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key

                <FilesMatch "\.(cgi|shtml|phtml|php)$">
                                SSLOptions +StdEnvVars
                </FilesMatch>
                <Directory /usr/lib/cgi-bin>
                                SSLOptions +StdEnvVars
                </Directory>

        </VirtualHost>
     </IfModule>

### Modifying the HTTP Host File to Redirect to HTTPS

Modified Files: /etc/apache2/sites-available/000-default.conf

     <VirtualHost *:80>
        . . .

        Redirect "/" "https://68.218.47.211/"

        . . .
     </VirtualHost>

### Enabling the Changes in Apache

Enabled mod_ssl, the Apache SSL module, and mod_headers, which is needed by some of the settings in the SSL snippet, with the a2enmod command:

     $ sudo a2enmod ssl
     $ sudo a2enmod headers

enabled SSL Virtual Host with the a2ensite command:

` sudo a2ensite default-ssl `

enabled ssl-params.conf file, to read in the values you set:

` sudo a2enconf ssl-params `

Check to make sure that there are no syntax errors in your files with a test:

` sudo apache2ctl configtest `

![image](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/bf085735-474d-43d1-a10e-3750eb14289d)

This is the correct output

### Modify Document root for default-ssl.conf (this sets the homepage documents of the server)
Modified Files: /etc/apache2/sites-available/default-ssl.conf 

     <VirtualHost _default_:443>
        . . .

        DocumentRoot /var/www/owncloud

        . . .
     </VirtualHost>

### Restart Apache2

` sudo systemctl restart apache2 `

### Can Successfully open site with https

![image](https://github.com/farhayden/group-d-sys-admin-tasks/assets/83617997/7afe50bf-7a9b-45c7-89c2-1ede3db120bb)





