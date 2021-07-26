## Sakila
https://downloads.mysql.com/docs/sakila-db.tar.gz
1. sakila-db/sakila-schema.sql
1. sakila-db/sakila-data.sql
## TPC-H 
![TPC-H schema](https://docs.snowflake.com/en/_images/sample-data-tpch-schema.png)

## Sample Order Lines

```
util.importTable("https://objectstorage.ap-seoul-1.oraclecloud.com/n/cn9yc2hk0gzg/b/MySQL/o/order-lines%2Fexport.csv", {schema: "tpch_1024", table: "SampleOrderLinesLarge", dialect: "csv-unix", skipRows: 1, showProgress: true})
```