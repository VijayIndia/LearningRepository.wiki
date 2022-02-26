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

so Applications faces **Data intensive application challenges** and not Compute intensive application challenges.

3)Many Services are expected to be **highly available** with less outages or maintenance.

**Key components of Data System:**

|Database|Cache|Index|Stream Processing|Batch Processing|
|--------|-----|-----|-----------------|----------------|
|Permanently Storing data|Speed up Read|Searching or Filtering by Keys|Handle Data Asynchronously|Splitting the large-sized accumulated data|

Redis is a DataStore(can store files and db) but can also be a MQ.<br>
Apache Kafka is a MQ but can also be an Database<br>
Memcache - Application managed Caching layer.<br>
ElasticSearch - Full-text search

![](https://user-images.githubusercontent.com/15185122/155851714-2a70951f-bf0d-4781-b795-406bea2e9197.png | width=100)
![](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/assets/ddia_0101.png)
