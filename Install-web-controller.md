Prepare a VirtualHost for Nidan, creating nidan.conf inside /etc/apache2/sites-available with:

    <VirtualHost _default_:80>
	ServerAdmin webmaster@localhost

	DocumentRoot /home/web/default

	<Directory /home/web/default>
	    Require all granted
	    AllowOverride All
	</Directory>

	ErrorLog ${APACHE_LOG_DIR}/error-nidan.log
	CustomLog ${APACHE_LOG_DIR}/access-nidan.log combined

	ServerName nidan
    </VirtualHost>

or, if you want to use SSL (**strongly suggested**):

    <IfModule mod_ssl.c>
	<VirtualHost _default_:443>
		ServerAdmin webmaster@localhost

		DocumentRoot /home/web/default

		ErrorLog ${APACHE_LOG_DIR}/error-nidan-ssl.log
		CustomLog ${APACHE_LOG_DIR}/access-nidan-ssl.log combined

		<FilesMatch "\.(cgi|shtml|phtml|php)$">
				SSLOptions +StdEnvVars
		</FilesMatch>
		<Directory /usr/lib/cgi-bin>
				SSLOptions +StdEnvVars
		</Directory>

		ServerName nidan

                SSLEngine on

                SSLCertificateFile      /etc/ssl/certs/apache-selfsigned.crt
                SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key

                <FilesMatch "\.(cgi|shtml|phtml|php)$">
                                SSLOptions +StdEnvVars
                </FilesMatch>
                <Directory /usr/lib/cgi-bin>
                                SSLOptions +StdEnvVars
                </Directory>

		<Directory /home/web/default>
		    Require all granted
		    AllowOverride All
	    	</Directory>

                BrowserMatch "MSIE [2-6]" \
                               nokeepalive ssl-unclean-shutdown \
                               downgrade-1.0 force-response-1.0

	</VirtualHost>
    </IfModule>

Remember to create SSL keys and certs. A useful guide: [https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-apache-in-ubuntu-16-04](https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-apache-in-ubuntu-16-04)

(change DocumentRoot as you want)

Then copy all files and directories in /web directory to DocumentRoot path (i.e. /home/web/default).

Now activate with:

     a2ensite nidan (or nidan-ssl)

and enable required modules with:

     a2enmod rewrite ssl 

Now configure a new database 'nidan' on DBMS, adding an user and grant all right to the db.

At the end, open config.inc.php and configure database access with right credentials:

    $CFG["db_host"] = "localhost";
    $CFG["db_user"] = "nidan";
    $CFG["db_password"] = "nidan";
    $CFG["db_name"] = "nidan";

All done !
