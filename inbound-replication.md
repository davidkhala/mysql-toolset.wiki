## Current limitations of MySQL Database Service
- Inbound Replication is not managed functionality. The user is reponsible for configuring and maintaining the channel
- Only Row-based replication supported. Only GTID-based replication is supported.
- Multi-source replication is not supported. Replication filters are not supported.
- Changes to the mysql schema are not replicated and cause replication to stop.
- Source must run with the same `lower_case_table_names` value as target DB System. 
- The inbound applier runs under the privileges of the DB System's admin user. 

### Source side Configuration
- A replication user must be configured on the source server, for example a user named `rpluser001` with the password `Rpl001#!`
     ```
     CREATE USER rpluser001@'%' IDENTIFIED BY 'Rpl001#!' REQUIRE SSL; ## 'REQUIRE SSL' requires the server to permit only encrypted connections
     GRANT REPLICATION SLAVE on *.* to rpluser001@'%';
     ```
- The MySQL source server's `GTID_MODE` variable must be set to `ON`. 
    - Verify the current `GTID_MODE` by `select @@gtid_mode;`
        - MDS HA has `GTID_MODE` default to `ON` 
    - If `GTID_MODE` is off, 
        - Find more in https://dev.mysql.com/doc/refman/8.0/en/replication-mode-change-online-enable-gtids.html
        - TODO try this instead 'https://lefred.be/content/using-mysql-database-service-for-wordpress/'

### Target side Configuration
- Create a replication channel on OCI Console
- `It is not possible to create a channel on a DB System with High Availability enabled.`
   - MDS HA as Source, Heatwave as Target. :heavy_check_mark: Supported
   - Heatwave as Source, MDS HA as Target. :x: Not supported

## Trouble shoot
- Q: after creating replication channel status coming as `need attention`. Error message discplayed as " The Channel is not receiving transactions due to errors (MY-2003, Fri Jul 02 10:23:48 GMT 2021). The connection may be in progress"
    - Confirm both in same VCN and properly configure security list. 
    - login into MDS and run sql to view error stack: `show replica status;`
- Q: Got fatal error 1236 from master when reading data from binary log: 'Cannot replicate because the master purged required binary logs. Replicate the missing transactions from elsewhere, or provision a new slave from backup. Consider increasing the master's binary log expiration period. The GTID set sent by the slave is ''

- `select * from performance_schema.replication_connection_status` 
    - shows the current status of the I/O thread that handles the replica's connection to the source
    - run on Source
- `select * from performance_schema.replication_applier_status_by_worker`
    - shows details of the transactions handled by applier threads on a replica
    - run on Target
- Other [TroubleShoot](https://docs.oracle.com/en-us/iaas/mysql-database/doc/troubleshooting.html#MYAAS-GUID-A681C832-E480-41BD-B51F-5818045C35C5)