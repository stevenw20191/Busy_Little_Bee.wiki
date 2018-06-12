Note: below are based on Mac OS

1. #install/uninstall mysql on mac os:
    $ brew install mysql
    $ brew uninstall mysql
2. Start/Stop mysql
    $ brew services start mysql
    $ brew services stop mysql
3. List all service on Mac 
    $ brew services list
4. By default, mysql on local just have root user, not need password, but using below command to set password:
    "SET PASSWORD FOR 'jeffrey'@'localhost' = 'auth_string'" in sql bench
5. On local DB, we need set time_zone table explicitly using below command:
    "shell> mysql_tzinfo_to_sql /usr/share/zoneinfo | mysql -u root mysql", otherwise, some global variable like '@@SESSION .time_zone','America/Chicago' can not be recognized in sql scripts.
6. 