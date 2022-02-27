**Index:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1)Fundamental design of Data intensive Applications<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2)Migrating data from Single machine to Distributed System<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3)Deriving DataSet from other dataset and streaming<br>

# Fundamental design of Data intensive Applications

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1)Requirements of Distributed Systems


**Requirements of Distributed Systems:**<br>

1)&nbsp;Facebook, Google needs to handle huge volumes of traffic day by day , whereas challenges with it are
|Key Components|Speed|Solution|
|--------------|-----|--------|
|CPU Clock|Not increasing to meet demands|Multi-core processor|
|Network|increasing rapidly|Not needed|
|Data|--|Discussed in this book| 

which means inorder to match Network speed with processing speed, **Parallelism** is a must need to match this demand.

2)&nbsp;
|Data intensive Application Challenges|Compute intensive Application Challenges|
|--------------------------|------------------------------|
|1.Quantity of Data,<br>   |1.Only Cpu clock cycle is a bottleneck but it can be resolved with Multi-core processor|
|2.Complexity of Data,<br> | |
|3.Speed in which Data needs to be changed||

so Applications faces **Data intensive application challenges** and not Compute intensive application challenges.<br>

3)Many Services are expected to be **highly available** with less outages or maintenance.<br>

**Key operations of Data System:**

|Database|Cache|Index|Stream Processing|Batch Processing|
|--------|-----|-----|-----------------|----------------|
|Permanently Storing data|Speed up Read|Searching or Filtering by Keys|Handle Data Asynchronously|Splitting the large-sized accumulated data|

**Problems with Traditional Methods:**

1)Traditional Database as a single tool won't be able to serve all the above operations of datasystem.<br>
2)At the same time , we have certain new tools which as a single tool can do multiple operations of the data system.<br>

Ex:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Redis** is a DataStore(can store files and db) but can also be a MQ.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Apache Kafka** is a MQ but can also be an Database<br>

But still a single tool can't do multiple operations together. So we need to split the operations as **Task** and they are combined together by Application Code(Java)<br>
Application code will be the middle men and trigger different datasystem operations as required.<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Memcache** - Application managed Caching layer.<br>
ElasticSearch - Full-text search<br>

<img src="https://camo.githubusercontent.com/23346ec21d251f8f317b98df41cf057cacf280d4c9b01d1c4ab2c4777e0b0536/68747470733a2f2f7777772e6f7265696c6c792e636f6d2f6c6962726172792f766965772f64657369676e696e672d646174612d696e74656e736976652d6170706c69636174696f6e732f393738313439313930333036332f6173736574732f646469615f303130312e706e67" alt="" data-canonical-src="https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/assets/ddia_0101.png" width="800" height="600">

Ex:<br>
**Flow-1 :** Application code updates data to search-index and also performs search using Full-Text search.(ElasticSearch is a full-text search engine)- Just like i worked in Verizon company.<br>
**Flow-2 :** Application triggers Asynchronous Tasks flow , where data is passed to MQ and so on.<br>
**Flow-3 :** Application updates Database and In-memory cache and reads data from it.<br>

**Problems with this approach:**<br>
|Reliablity|Scalability|Maintainability|
|----------|-----------|---------------|
|1)Data remains correct and complete even when internally wrong|1.Scaling an increased load|1.Overtime Many different people will work on the system, it should be adaptable to new use case and maintain current behaviour.|
|2)Consistent performance , even when system is degraded ?<br>|||
|3)i)Inorder to increase reliability , we need to be handling Fault by building a fault-tolerant system.<br>ii)For that we need to trigger the faults deliberately at server level and application level.<br> **Ex:The Netflix Chaos Monkey** is used to fail the server|||
|Hardware faults are pretty common that with a strong cluster of 10,000 disks, we should be expecting an average of one disk to die per day.|||

