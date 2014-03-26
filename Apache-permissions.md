There have been some reports on Apache setups giving grief to access the trell component, especially under Ubuntu. This guide tries to fix the 403-error.

## The solution

Add 

    <Directory /usr/var/trell/>
        Options +Indexes
        AllowOverride All
        Order deny,allow
        Allow from all
    </Directory>

to the ```/etc/apache2/apache2.conf``` file.