InfluxDB is a time-series database for tracking real-time data from operations monitoring, sensors, etc.

1. To install Influx-DB follow [this](https://docs.influxdata.com/influxdb/v2.7/install/) procedure.
2. To instal Influc-CLI follow [this](https://docs.influxdata.com/influxdb/v2.7/tools/influx-cli/) procedure. This allows you to _interact with and manage your InfluxDB instance. Write and query data, generate InfluxDB templates, export data, and more_.

## Important concepts:
* **Bucket:** Named location where the time-series database is stored. It is defined to be a database + retention policy. A bucket looks like this:

![image](https://github.com/rvizarreta/Mx2_Detector/assets/34606228/f9a00ef0-7542-4e95-8487-be6319d53508)

* **Timestamp:** All data stored has a timestamp registered too.
* **Measurement:** Measurement name (always a string!). It acts as a container of tags, fields, and timestamps. Make sure you use a measurement name that describes your data for simplicity. In the bucket above, census indicates that the data stores the number of bees and ants.
* **Field:** Contains __field_ and __value_ columns. The former represent the name of the field and the later its value.
* **Tags:** Additional information stored as strings and metadata.

## Basic commands:
The last version of InfluxDB allows you to use a UI interface to create and manage buckets. Because that is out of the scope of our desired implementation, we will focus only on the basic shell commands as explained [here](https://www.youtube.com/watch?v=Vq4cDIdz_M8). However, notice that for creating a new bucket you will have to use the UI interface as explained in the documentation. I couldn't find a way to use the terminal for that.

To open the InfluxDB shell (assuming you already started a influxDB session using `Influxd`):

```bash
influx v1 shell
```

Show buckets (databases):
```bash
show databases
```

Use bucket named 'datatest':
```bash
use datatest
```

Insert measurement, field, and value:
```bash
insert cpu,host=node1 value=10
insert cpu,host=node2 value=20
insert cpu,host=node3 value=15
```

See all elements from cpu:
```bash
select * from cpu
```
