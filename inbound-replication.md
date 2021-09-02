## Prerequisite
- Source must run with the same `lower_case_table_names` value as target DB System

### Source side Configuration
- A replication user must be configured on the source server, for example a user named `rpluser001` with the password `Rpl001#!`
     ```
     CREATE USER rpluser001@'%' IDENTIFIED BY 'Rpl001#!' REQUIRE SSL; ## 'REQUIRE SSL' requires the server to permit only encrypted connections
     GRANT REPLICATION SLAVE on *.* to rpluser001@'%';
     ```
- The MySQL source server's `GTID_MODE` variable must be set to `ON`. Find more in https://dev.mysql.com/doc/refman/8.0/en/replication-mode-change-online-enable-gtids.html
     ```
    SET @@GLOBAL.ENFORCE_GTID_CONSISTENCY = ON;
    SET @@GLOBAL.GTID_MODE = ON;
    ```

### Target side Configuration
- Create a replication channel on OCI Console
- `It is not possible to create a channel on a DB System with High Availability enabled.`
   - MDS HA as Source, Heatwave as Target. :heavy_check_mark: Supported
   - Heatwave as Source, MDS HA as Target. :x: Not supported
