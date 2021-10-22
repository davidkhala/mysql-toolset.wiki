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
-  Flush Oracle Linux Firewall
    ```
    sudo firewall-cmd --permanent --add-port=3306/tcp
    sudo firewall-cmd --reload
    ```
