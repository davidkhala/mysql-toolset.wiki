

# Marketplace image
## [Connection](https://dev.mysql.com/doc/refman/8.0/en/mysql-oci-marketplace-connecting.html)
- set new root password (get and replacing init password)
```
curl https://raw.githubusercontent.com/davidkhala/mysql-toolset/main/mysql.sh | bash -s set-root-password $password --init
```
- create a new user `root` with remote origin access right
   
```
CREATE USER 'root'@'%' IDENTIFIED BY 'MyNewPass4!';
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%'; -- THIS IS RISKY!
```