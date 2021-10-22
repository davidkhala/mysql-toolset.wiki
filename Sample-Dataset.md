## Sakila
https://downloads.mysql.com/docs/sakila-db.tar.gz
1. sakila-db/sakila-schema.sql
1. sakila-db/sakila-data.sql
## TPC-H 
![TPC-H schema](https://docs.snowflake.com/en/_images/sample-data-tpch-schema.png)

## Sample Order Lines
Definition
```
create schema if not exists order_lines;
use order_lines;
CREATE TABLE IF NOT EXISTS `order_lines.SampleOrderLinesLarge` (
  `ORDER_LINE_ID` varchar(4) NOT NULL,
  `ORDER_ID` varchar(5) NOT NULL,
  `ORDER_PRIORITY` text,
  `CUSTOMER_ID` varchar(5) NOT NULL,
  `CUSTOMER_NAME` text,
  `CUSTOMER_SEGMENT` text,
  `CITY` text,
  `PRODUCT_CATEGORY` text,
  `PRODUCT_SUB_CATEGORY` text,
  `PRODUCT_CONTAINER` text,
  `PRODUCT_NAME` text,
  `PROFIT` double NOT NULL,
  `QUANTITY_ORDERED` int NOT NULL,
  `SALES` double NOT NULL,
  `DISCOUNT` double NOT NULL,
  `GROSS_UNIT_PRICE` double NOT NULL,
  `SHIPPING_COST` double NOT NULL,
  `SHIP_MODE` text,
  `SHIP_DATE` date NOT NULL,
  `ORDER_DATE` datetime DEFAULT NULL,
  PRIMARY KEY (`ORDER_LINE_ID`)
) ENGINE=InnoDB
```

Import

```
curl https://raw.githubusercontent.com/davidkhala/mysql-toolset/main/HeatWave/importTable-order-lines.js | mysqlsh --uri <user>@<domain>:3306 
```

data optimizer

[TBD]


Switch to second engine
```
alter table SampleOrderLinesLarge secondary_engine RAPID;


ALTER TABLE SampleOrderLinesLarge SECONDARY_LOAD;
```