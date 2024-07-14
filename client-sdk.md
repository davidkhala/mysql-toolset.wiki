# MySQL C API
- latest doc: https://dev.mysql.com/doc/c-api/8.0/en/c-api-implementations.html
- Support: Rust
Client programs refer to C API header files at compile time and link to a C API library file, libmysqlclient, at link time.


[Download](https://dev.mysql.com/downloads/c-api/)
## windows install
- [ ] not work
1. install a **MySQL Server distribution.**
- It is not bundled in Mysql **Client Only** pack (workbench, shell, router)

2. `setx MYSQLCLIENT_LIB_DIR "C:\Program Files\MySQL\MySQL Server 8.0\lib"`

- [ ] 