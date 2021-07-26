## Sakila
https://downloads.mysql.com/docs/sakila-db.tar.gz
1. sakila-db/sakila-schema.sql
1. sakila-db/sakila-data.sql
## TPC-H 
![TPC-H schema](https://docs.snowflake.com/en/_images/sample-data-tpch-schema.png)

## Sample Order Lines
Definition
```
CREATE TABLE `SampleOrderLinesLarge` (
  `ORDER_LINE_ID` VARCHAR(4) NOT NULL,
  `ORDER_ID` VARCHAR(5) NOT NULL,
  `ORDER_PRIORITY` text,
  `CUSTOMER_ID` VARCHAR(5) NOT NULL,
  `CUSTOMER_NAME` text,
  `CUSTOMER_SEGMENT` text,
  `CITY` text,
  `PRODUCT_CATEGORY` text,
  `PRODUCT_SUB_CATEGORY` text,
  `PRODUCT_CONTAINER` text,
  `PRODUCT_NAME` text,
  `PROFIT` double Not NULL,
  `QUANTITY_ORDERED` int Not NULL,
  `SALES` double Not NULL,
  `DISCOUNT` double Not NULL,
  `GROSS_UNIT_PRICE` double Not NULL,
  `SHIPPING_COST` double Not NULL,
  `SHIP_MODE` text,
  `SHIP_DATE` date Not NULL,
  `ORDER_DATE` datetime DEFAULT NULL
  
) ENGINE=InnoDB
```



```
curl https://raw.githubusercontent.com/davidkhala/mysql-toolset/main/HeatWave/importTable-order-lines.js | mysqlsh -uri <user>@<domain>:3306 
```
