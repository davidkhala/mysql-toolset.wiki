```
CREATE user 'oacadmin'@'%' identified by 'Dk900415@';
Grant all privileges on `%`.* to oacadmin
```

The located VCN of both OAC and Heatwave must enable `DNS Domain Name`, otherwise OAC `Private Access Channel` cannot configure valid `DNS Zones`