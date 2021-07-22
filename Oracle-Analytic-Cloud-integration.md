## Prerequisite for MySQL Data Service instance
1. During provision, [Advanced Options] is required to specify more config in tab [Networking]
    - `Hostname` is a must to give this MDS instance an `Internal FQDN`, which is a must for OAC connection

1. (optinonal) Create a dedicated user for OAC connection
```
CREATE user 'oacadmin'@'%' identified by 'Welcome#123';
Grant all privileges on `%`.* to oacadmin
```
## Prerequisite for OAC instance
1. Create OAC instance of properties
  - Access Type == Public (no VCN subnet specified)
  - Feature Set == `Enterprise Analytics`
  - Use at least 2 OCPU instead of `1 OCPU (non-production)`, some tables in `tpch` excceed the 125000 row size limit of 1 OCPU
1. Wait 11 minutes for OAC instance creation
1. Resources: `Private Access Channel` -> [Configure Private Access Channel]
   - `Self-Service Analytics` OAC instance does not have this section
   - The located VCN of MySQL Data Service must enable `DNS Domain Name`, otherwise OAC `Private Access Channel` cannot configure valid `DNS Zones`
   - Wait 75 minutes
1. Go into OAC [Analytics Home Page], Create Connection -> MySQL
   - `Connection Name`: unique in OAC
   - `Host`: Internal FQDN for MySQL DB System
   - `Port`: 3306
   - `Database Name`: the schema (after connection established, Data Set will not be limited to display this schema)
   - `Username`: reuse DB System admin user is acceptable
   - `Password`
   