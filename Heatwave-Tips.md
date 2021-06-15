[A HeatWave cluster supports up to 24 nodes.](https://dev.mysql.com/doc/heatwave/en/heatwave-introduction.html)
- Clients and applications do not connect to the HeatWave cluster directly. Queries that meet certain prerequisites are automatically offloaded from the MySQL DB System to the HeatWave cluster for accelerated processing
- Loading table is required to use HeatWave
- When a table is loaded, data is sliced horizontally and distributed among HeatWave nodes. 
- After a table is loaded, changes to a table's data on the MySQL DB System node are automatically propagated to the HeatWave nodes. No user action is required to keep data synchronized. For more information