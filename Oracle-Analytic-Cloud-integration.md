```
CREATE user 'oacadmin'@'%' identified by 'Welcome#123';
Grant all privileges on `%`.* to oacadmin
```
1. Create OAC instance of Public Access Type (no VCN subnet specified)
1. Wait 30 minutes for OAC instance creation
1. `Create Private Access Channel Link` -> `Configure Private Access Channel`
The located VCN of Heatwave must enable `DNS Domain Name`, otherwise OAC `Private Access Channel` cannot configure valid `DNS Zones`