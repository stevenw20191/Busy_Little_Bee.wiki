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
6. For Unit test, like some embedded db "wix.mysql.EmbeddedMysql", we also need dynamically load time_zone table, we can dump time_zone sql using "mysql_tzinfo_to_sql /usr/share/zoneinfo > zone_import.sql", or download from "[http://dev.mysql.com/downloads/timezones.html](http://dev.mysql.com/downloads/timezones.html)"
7. All time zone table are in mysql schema, so need add line " use 'mysql' " in Step 6 scripts.
8. Using "show tables" or "show tables in SCHEMA_NAME" command to show all table in one schema.
   using "show databases" command to show all schema in one db.

9. Another start mysql server daemon is "mysql.server start" on Mac Os

reference:
  - [https://dev.mysql.com/doc/refman/8.0/en/time-zone-support.html](https://dev.mysql.com/doc/refman/8.0/en/time-zone-support.html)
  - h[https://gist.github.com/nrollr/3f57fc15ded7dddddcc4e82fe137b58e](https://gist.github.com/nrollr/3f57fc15ded7dddddcc4e82fe137b58e)
