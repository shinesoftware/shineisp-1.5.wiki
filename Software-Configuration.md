In order to use ShineISP you have to follow these simple configuration steps:

### Files and Directories

You have to create some **writable directories** in your local copy:

- data (Writable)
    - cache
    - log
    - ZfcDatagrid

These directories must be writtable from the Web Server. If the directories have been not created by the software, create them and set the owner and the permissions. You **must not set 777 permissions** but the apache permissions and the right apache owner (eg. www-data) to all the files and directories.

### Locale Configuration
ShineISP is ready to the internationalization of the pages but you need to install the Gettext module. In a Debian server like you have to use this command: 

    sudo apt-get install gettext
    sudo apt-get install php5-intl

Now restart the Apache.

