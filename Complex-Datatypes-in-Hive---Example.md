# Complex Datatypes in Hive
  1. Array - array elements can be accessed through index value
  2. Map - map elements can be accessed through KEY value
  3. struct - struct elements can be accessed through '.'

# Create a table in Hive with the complex data types:

hive> CREATE TABLE employeedata(empid int, ename string,

 skillset array<string>,

 phone map<string,string>, address struct<street:string,city:string,pin:string>)

 ROW FORMAT DELIMITED FIELDS TERMINATED BY '\t'

 COLLECTION ITEMS TERMINATED BY ','

 MAP KEYS TERMINATED BY ':'

 LINES TERMINATED BY '\n';

# Save below data in local path under complexdata.txt (fields terminated by '\t')

1001	sai	hadoop,java,sql,spark	PC:8327456136,OC:8327350236	6416 vineland,orlando,32819

1002	ritesh	c#,html,css	PC:9808333818,OC:9802060718	4604 cason cove,orlando,32811

1003	shu	hive,sqoop,pig	PC:8327456137,OC:8327350237	16100 greater houston,houston,77058

# Load data from complexdata.txt into employeedata table

  hive> load data local inpath '/home/cloudera/complexdata.txt' into table employeedata;

# Querying data in employeedata Table:
**hive> select * from employeedata;**

1001	sai	["hadoop","java","sql","spark"]	{"PC":"8327456136","OC":"8327350236"}	{"street":"6416 vineland","city":"orlando","pin":"32819"}

1002	ritesh	["c#","html","css"]	{"PC":"9808333818","OC":"9802060718"}	{"street":"4604 cason cove","city":"orlando","pin":"32811"}

1003	shu	["hive","sqoop","pig"]	{"PC":"8327456137","OC":"8327350237"}	{"street":"16100 greater houston","city":"houston","pin":"77058"}


**hive> select phone['PC'] from employeedata;**

8327456136

9808333818

8327456137

Time taken: 0.319 seconds, Fetched: 3 row(s)

**hive> select phone['OC'] from employeedata;**

8327350236

9802060718

8327350237

**hive> select address.street from employeedata;**

6416 vineland

4604 cason cove

16100 greater houston


**hive> select address.pin from employeedata;**

32819

32811

77058
