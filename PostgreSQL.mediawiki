FUDforum provides out of the box support for '''PostgreSQL''' (PgSQL) databases.

One of the following PHP drivers must be implemented to enable Postgres support:
* pgsql
* pdo_mysql (Portable Data Objects interface) 

== Create a database ==
Create the initial database with pgAdmin or one of the below methods:

Method 1:
 $ ./psql -U postgres 
 Password for user postgres: 
 psql.bin (10.3)
 Type "help" for help.
 
 postgres=# create database fuddb;
 CREATE DATABASE
 postgres=# create user fuduser;
 CREATE ROLE
 postgres=# alter role fuduser with password 'your_secret_password';
 ALTER ROLE
 postgres=# grant all privileges on database fuddb to fuduser;
 GRANT
 postgres=# alter database fuddb owner to fuduser;
 ALTER DATABASE

Method 2:
 cd postgresql/bin
 ./createuser -U postgres fuduser -S -D -R -P
 ./createdb -U postgres fuddb -O fuduser
