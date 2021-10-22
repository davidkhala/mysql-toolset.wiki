## [Connection](https://dev.mysql.com/doc/refman/8.0/en/mysql-oci-marketplace-connecting.html)
- Default admin: `root`
- init password
    ```
    curl https://raw.githubusercontent.com/davidkhala/mysql-toolset/main/mysql.sh | bash -s showInitRootPassword
    ```
- setup password in one line
   -  `mysql -uroot -p $(curl https://raw.githubusercontent.com/davidkhala/mysql-toolset/main/mysql.sh | bash -s showInitRootPassword)`