[A HeatWave cluster supports up to 24 nodes.](https://dev.mysql.com/doc/heatwave/en/heatwave-introduction.html)
- Clients and applications do not connect to the HeatWave cluster directly. Queries that meet certain prerequisites are automatically offloaded from the MySQL DB System to the HeatWave cluster for accelerated processing

## Load table
### Prepare
- The tables accessed by the queries you intend to run must be loaded into the HeatWave cluster
- Take time to identify the tables that your queries access. For example, if your queries access data in a particular schema, you would load the tables belonging to that schema.
- identify table columns to exclude. Columns to exclude are 1. Columns with unsupported data types. 2. Columns that are not relevant to the queries you intend to run
    - To exclude a column, specify the NOT SECONDARY column attribute in a CREATE TABLE or ALTER TABLE statement
    - e.g `ALTER TABLE orders MODIFY description BLOB NOT SECONDARY;`
- Encoding String Columns
    - HeatWave supports two string column encoding types: 
        - Variable-length encoding (VARLEN) & Dictionary encoding (SORTED)
    - variable-length encoding(VARLEN) is applied to CHAR, VARCHAR, and TEXT-type columns by default
    - variable-length encoding is recommended to run JOIN operations
  





##
- When a table is loaded, data is sliced horizontally and distributed among HeatWave nodes. 
- After a table is loaded, changes to a table's data on the MySQL DB System node are automatically propagated to the HeatWave nodes. No user action is required to keep data synchronized. For more information

