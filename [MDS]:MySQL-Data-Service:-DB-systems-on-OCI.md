MDS public endpoint
- https://einstein.oracle.com/apex/f?p=300000:Q:117303034888538::::QUESTION:direct-connection-from-on-premise-to-mysql-database-service-2781
- For security reasons, it is not possible to assign a public IP directly to the MySQL endpoint, only private IPs.
- Load Balancing service isn't designed to support MySQL protocol. 
- As an alternative, you can install **[MySQL Router](https://gist.github.com/alastori/005ebce5d05897419026e58b9ab0701b)** in a Compute VM to redirect the traffic to MySQL endpoints.

# Features
[APEX 22.1+ allows APEX componentsto visualize data directly from the MySQL database](https://asktom.oracle.com/pls/apex/asktom.search?oh=18245)



## Provision
### Before provision
1. Create VCN/Subnets
1. Create a Group
    1. Create a group for your users.
    1. Add the users to the group.
1. Create Policies
Create a policy in the root compartment with the following statements:
    - Allow group <group_name> to {SUBNET_READ, SUBNET_ATTACH, SUBNET_DETACH, VCN_READ, COMPARTMENT_INSPECT} in [ tenancy | compartment <compartment_name> | compartment id <compartment_ocid> ]
    - Allow group <group_name> to manage mysql-family in [ tenancy | compartment <compartment_name> | compartment id <compartment_ocid> ]
    - Allow group <group_name> to use tag-namespaces in tenancy

### Create
1. Choose one option among [ Standalone | High Availability | HeatWave ]
1. Configure Hardware
  - MySQL.HeatWave.VM.Standard.E3 is (16 core, 512GB) the only option for now
  - Configure Data Storage size, default is 1024 GB
## Limit
- general query log is not available
- MySQL Enterprise Audit is not on roadmap