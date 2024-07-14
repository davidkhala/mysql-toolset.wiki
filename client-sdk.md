# MySQL C API
- latest doc: https://dev.mysql.com/doc/c-api/8.0/en/c-api-implementations.html
- Support: Rust
Client programs refer to C API header files at compile time and link to a C API library file, libmysqlclient, at link time.

## windows install
1. install a **MySQL Server distribution.**
- It is not bundled in Mysql **Client Only** pack (workbench, shell, router)

setx MYSQLCLIENT_LIB_DIR "C:\Program Files\MySQL\MySQL Connector C 6.1\lib\vs14"
