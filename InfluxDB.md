# InfluxDB
## General information
https://docs.influxdata.com/influxdb/v1.8/introduction/get-started/

##  Get into influx CLI
* Run bash in influxdb container: `docker exec -it influxdb bash`
* Then start the influxdb shell with: `influx`

## Log into inluxDB / Change password
* Log into influx `>auth / username: / password: xxx`
* Change Password with: `> SET PASSWORD FOR <user> = <'PASSWORD'>`

## Create / delete Database
* Create database with: `> CREATE DATABASE <database_name>`

  **Sample 1:** `> CREATE DATABASE BREWERY`

  **Sample 2:** `> CREATE DATABASE "BREWERY" WITH DURATION 30d REPLICATION 1`

* Show all influx databases with:
```
> SHOW DATABASES
name: databases
name
----
DBONE
_internal
BREWERY
```
* Delete database with: `> DROP DATABASE <dbname>`


## Show measurements (tables)
```
> USE <database>
> SHOW MEASUREMENTS
name: measurements
name
----
RSSI
battery
gravity
iSpindel
interval
temp_units
temperature
test
tilt
```
## Show series & Show field keys
```
> USE <database>
> SHOW SERIES
key
---
RSSI
battery
gravity
iSpindel
interval
```

* Delete data series with: `> DROP SERIES FROM /.*/`

```
> USE <database>
> SHOW FIELD KEYS
name: RSSI
fieldKey fieldType
-------- ---------
key      string
sender   string
value    string

name: battery
fieldKey fieldType
-------- ---------
key      string
sender   string
value    string
```


## Insert data into Database

* Insert and show data to database:
```
> USE BREWERY
Using database BREWERY
> INSERT fermentation,location=albaum temperature=20
> SELECT * FROM "fermentation"
name: fermentation
time                location temperature
----                -------- -----------
1639416358939314220 albaum   20
```

## Continuous Queries
* Info: https://docs.influxdata.com/influxdb/v1.8/query_language/continuous_queries/
* Show Continuous Query `> SHOW CONTINUOUS QUERIES`
* Sample:
```
> SHOW CONTINUOUS QUERIES
name: DBONE
name query
---- -----

name: _internal
name query
---- -----

name: BREWERY
name query
---- -----

name: test
name query
---- -----
```

* Create Continuous Query
```
CREATE CONTINUOUS QUERY <cq_name> on <database_name>
BEGIN
SELECT <function>(<stuff>) INTO <destination_measurement>
FROM <source_measurement>
GROUP BY time(<interval>),[tags] 
END
```
**Sample 1:**
```
CREATE CONTINUOUS QUERY "1_min_samplerate" ON "BREWERY" 
BEGIN 
SELECT mean(*) INTO "mean_fermentation" 
FROM "fermentation" 
GROUP BY time(1m) 
END
```

```
SELECT * FROM mean_fermentation

name: mean_fermentation
time                mean
----                ----
1639750800000000000 17
```

**Sample 2:**
```
CREATE CONTINUOUS QUERY "cq_basic_br" ON "BREWERY" 
BEGIN
SELECT mean(*) INTO "mean_fermentation"."autogen".:MEASUREMENT 
FROM /.*/ GROUP BY time(1m),*
END
```

```
SELECT * FROM mean_fermentation

name: mean_fermentation
time                mean
----                ----
1639750800000000000 17
```




* Delete Continuous Query `> DROP CONTINUOUS QUERY <continuous_query_name> ON <database_name>`


## Retention policy
* Info: https://docs.influxdata.com/influxdb/v1.8/query_language/manage-database/
* Show Retention Policy `> SHOW RETENTION POLICIES`
* Sample:
```
> use BREWERY
Using database BREWERY
> SHOW RETENTION POLICIES
name    duration shardGroupDuration replicaN default
----    -------- ------------------ -------- -------
autogen 0s       168h0m0s           1        true
```

* Create Retention Policy `> CREATE RETENTION POLICY <retention_policy_name> ON <database_name> DURATION <duration> REPLICATION <n>`

```
<duration> 
Units	Meaning
ns	nanoseconds (1 billionth of a second)
u or µ	microseconds (1 millionth of a second)
ms	milliseconds (1 thousandth of a second)
s	second
m	minute
h	hour
d	day
w	week
```
 


* Delete Retention Policy `> DROP RETENTION POLICY <retention_policy_name> ON <database_name>`
