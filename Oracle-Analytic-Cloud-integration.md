```
CREATE user 'oacadmin'@'%' identified by 'Welcome#123';
Grant all privileges on `%`.* to oacadmin
```
1. Create OAC instance of properties
  - Access Type == Public (no VCN subnet specified)
  - Feature Set == Enterprise Analytics
1. Wait 30 minutes for OAC instance creation
1. `Create Private Access Channel Link` -> `Configure Private Access Channel`
    > The located VCN of Heatwave must enable `DNS Domain Name`, otherwise OAC `Private Access Channel` cannot configure valid `DNS Zones`