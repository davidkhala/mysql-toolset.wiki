## Prerequisite Policies 

Create a policy in the root compartment with the following statements:

- Allow group <group_name> to {SUBNET_READ, SUBNET_ATTACH, SUBNET_DETACH, VCN_READ, COMPARTMENT_INSPECT} in [ tenancy | compartment <compartment_name> | compartment id <compartment_ocid> ]
- Allow group <group_name> to manage mysql-family in [ tenancy | compartment <compartment_name> | compartment id <compartment_ocid> ]
- Allow group <group_name> to use tag-namespaces in tenancy