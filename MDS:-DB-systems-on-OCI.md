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