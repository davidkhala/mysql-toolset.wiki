## Prerequisite for MySQL Data Service instance
1. During provision, [Advanced Options] is required to specify more config in tab [Networking]
  - `Hostname` is a must to give this MDS instance a FQDN, which is a must for OAC connection
  - `Internal FQDN` will never be shown in Endpoint section
1. Create a dedicated user for OAC connection
```
CREATE user 'oacadmin'@'%' identified by 'Welcome#123';
Grant all privileges on `%`.* to oacadmin
```
## Prerequisite for OAC instance
1. Create OAC instance of properties
  - Access Type == Public (no VCN subnet specified)
  - Feature Set == `Enterprise Analytics`
1. Wait 10-30 minutes for OAC instance creation
1. Resources: `Private Access Channel` -> [Configure Private Access Channel]
   - `Self-Service Analytics` OAC instance does not have this section
   - The located VCN of MySQL Data Service must enable `DNS Domain Name`, otherwise OAC `Private Access Channel` cannot configure valid `DNS Zones`
   - Wait 75 minutes
1. Go into OAC [Analytics Home Page], Create Connection -> MySQL
   - Can the host be IP?, there is not Internal FQDN for MySQL Heatwave 