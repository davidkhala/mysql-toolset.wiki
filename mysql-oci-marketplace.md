## [Connection](https://dev.mysql.com/doc/refman/8.0/en/mysql-oci-marketplace-connecting.html)
- Default admin: `root`
- get init password
    ```
    curl https://raw.githubusercontent.com/davidkhala/mysql-toolset/main/mysql.sh | bash -s showInitRootPassword
    ```
- log in mysql with init password
    ```
    mysql -uroot -p
    ```
  - TODO oneline way
- Reset init password
    ```
    ALTER USER 'root'@'localhost' IDENTIFIED BY 'MyNewPass4!';
    ```
- Now you might need to access the instance from outside, but no default user is created for it, since
```
mysql> select Host, User from mysql.user;
+-----------+------------------+
| Host      | User             |
+-----------+------------------+
| localhost | mysql.infoschema |
| localhost | mysql.session    |
| localhost | mysql.sys        |
| localhost | root             |
+-----------+------------------+
```
- create a new user `root` with remote origin access right
   
```
CREATE USER 'root'@'%' IDENTIFIED BY 'MyNewPass4!';
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%'; -- THIS IS RISKY!
```