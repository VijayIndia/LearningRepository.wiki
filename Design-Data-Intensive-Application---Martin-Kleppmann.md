**Index:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1)Fundamental design of Data intensive Applications<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2)Migrating data from Single machine to Distributed System<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3)Deriving DataSet from other dataset and streaming<br>


**Why Distributed Systems:**<br>

1)&nbsp;Facebook, Google needs to handle huge volumes of traffic day by day , whereas
|Key Components|Speed|Solution|
|--------------|-----|--------|
|CPU Clock|Not increasing to meet demands|Multi-core processor|
|Network|increasing rapidly|Not needed| 

which means inorder to match Network speed with processing speed, Parallelism is a must need to match this demand.

2)Many Services are expected to be highly available with less outages or maintenance.

|Data intensive Application Challenges|Computer intensive Application Challenges|
|--------------------------|------------------------------|
|1.Quantity of Data,<br>   |1.Cpu clock cycle bottleneck |
|2.Complexity of Data,<br> | |
|3.Speed in which Data needs to be changed||

Applications faces Data intensive application challenges and not Compute intensive application challenges.

|Database|Cache|Index|Stream Processing|Batch Processing|
|--------|-----|-----|-----------------|----------------|
|Permanently Storing data|Speed up Read|Searching or Filtering by Keys|Handle Data Asynchronously|Splitting the large-sized accumulated data|

Redis is a DataStore but can also be a MQ.<br>
Apache Kafka is a MQ but can also be an Database<br>
Memcache - Application managed Caching layer.<br>
ElasticSearch - Full-text search

![](https://user-images.githubusercontent.com/15185122/155851714-2a70951f-bf0d-4781-b795-406bea2e9197.png)
