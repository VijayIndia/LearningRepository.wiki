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
|Permanently Storing data|Speed up Read|Searching or Filtering by Keys|Handle Data Asynchronously|Splitting the large-sized accumulated data Ex:Hadoop|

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

**Twitter Case Study:**<br>
Components : Users - Followers and Followee, Tweets.<br>
General workflow:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i)Followee Posts tweets<br>&nbsp;&nbsp;&nbsp;&nbsp;ii)Write operation of Followes tweet is stored<br>&nbsp;&nbsp;&nbsp;&nbsp;ii)Followers HomeScreen loads(Requests new tweets data)<br>
Requirement:<br> 
&nbsp;&nbsp;&nbsp;&nbsp;Tweets needs to be delivered in less than 5 seconds for a max of 30 million users(followers).<br>
**Tweets flow:**
<img width="869" alt="gitData" src="https://user-images.githubusercontent.com/15185122/162225636-550a86bf-1dc4-4ec1-a913-90486f528a5f.png">
|Approach|Process|Advantages|Drawback|
|--------|-----|----------|----------|
|Approach1|<br>i)When homescreen loads,a sample DB query executes and fetches and populates data to homescreen<br>iii)Overall, A **lot of work is done during Read operation whereas less during Write operation** |)No need to maintain any Cache, as write/update for cache is extremely costly|i)Read operation is delayed(Followers), as data needs to be populated at runtime|
|Approach2|i)Data which needs to be shown in Followers Homescreen is pre-populated and maintained in cache<br> ii)Overall,A **lot of work is done during Write operation whereas less during Read operation** |i)Read operation is faster for follower <br>ii)Write operation is written faster(Followes tweet is stored)<br>|i)Updating Cache happens only in a timely manner<br>ii)Write operation of updating cache is tremendously costly.<br>For Ex: When a followee with 30 million follower tweets,it needs to be updated for all 30 millions followers<br>ii)Even if any of the followers followee posts tweet, this cache needs to be updated|

Twitter uses both Approach1 and Approach2 as it has its own merits and demerits.<br> For Ex:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i)Followees homepage will be loaded from cache as like Approach2(for normal celebrities with lesser number of tweets or with less followers)<bR>
&nbsp;&nbsp;&nbsp;&nbsp;ii)when a followee has more than 30 million followers or frequency of tweets is higher, then it follows Approach1<br>
So whenever a homescreen loads, cache is loaded and only for specific followees request is made and tweets are retrieved.<br> 

**Response time Calculation:** <br>
&nbsp;&nbsp;&nbsp;&nbsp;Performance of a system is measured in Response time<br>
&nbsp;&nbsp;&nbsp;&nbsp;Response time = Network time + TCP transmission time+Garbage collection time+ Server Code Execution time.<br> 
&nbsp;&nbsp;&nbsp;&nbsp;so these different layer contribute to the response time. There can be failures happening at any layer such as<br>
&nbsp;&nbsp;&nbsp;&nbsp;Loss Of NetworkPacket or TCP retransmission or Garbage collection pause or Page fault when reading from disk
So as response time varies for a request and due to the above factors, its important to measure time at client side, efficient way to calculate response time is by calculating with **percentiles**.<br>Median(response time) and not the mean(response time) should be used for calculation ,because median is the middle element whereas mean is totaltimetaken/n. Response time should be better atleast for median.
For Ex: P50 - Its the response time taken for 1 request for which 50% of requests are completed within that time, whereas another 50% of requests have taken more response time than this P50 response time.<br>

|Percentile|Usage|
|----|-----------|
|p50|Its the median response time, where 50% of the response time are calculated here|
|p95|95% of request will have the lesser time taken for response times,so only 5% h|
|p99|99% of time taken forresponse times|
|p99.9|ideal response time for 999 in 1000 requests|
|p99.99|9999 in 10,000 requests|

**Amazon Case study**
i)Amazon wants its internal services to respond within p99.9, for p99.9 ,99.9 is the theshold and 0.1 is called tail latency
i)Amazon usually analyzes and improves the tail latency performance.<br>
ii)It will analyze the reasons to bring down the response time of the remaining 0.1 percentile of people, because the person with most purchases will experience slowness and he will be in that 0.1 percentile.<br>
iii)As person with most purchases would be a loyal customer and as need to be given more importance, they always try to improve the response time of 99.9 percentile but not upto 99.99 percentile, as it requires a lot of compromises.<br>

**Load:**<br>
i)Distributing share across multiple machines is called as shared-nothing architecture<br>
ii)A good architecture involves a pragmatic mixture of vertical scaling and horizontal scaling.Ex: Several fairly powerful machines can still be simpler and cheaper than large number of small virtual machines.<br>

||||
|----|------|-------|
|Scaling Type|<table><thead><tr><th>Scaling Type</th><th>Reason</th></tr></thead><tbody><tr><td>Automatically increasing Load(Elastic)</td><td>Load is highly Unpredictable</td></tr><tr><td>Manual Load</td><td>Simpler and fewer opertaional surprise</td></tr></tbody></table>||
|Distributing Service|<table><thead><tr><th>Distributing Service</th><th>Usage</th></tr></thead><tbody><tr><td>Stateless Service</td><td>Straightforward and maintenance free</td></tr><tr><td>Stateful Service</td><td>Lot of Complexities,Ex: Database needs to be scaled up to the maximum level , only then distributed is recommended</td></tr></tbody></table>||
|Performance Factors|<table><thead><tr><th>Factors for consideration</th></tr></thead><tbody><tr><td>1.Volume of read</td></tr><tr><td>2.Volume of write</td></tr><tr><td>3.Volume of data to store</td></tr><tr><td>4.Complexity of Data</td></tr><tr><td>5.sponses time requirements</td></tr><tr><td>Access Patterns</td></tr></tbody></table>||
|Maintainability|<table><thead><tr><th>Maintainability</th></tr></thead><tbody><tr><td><b>Operability:</b>Easy for Operations team to run things smoothly.Solution is to have visibility on <b>System health</b></td></tr><tr><td><b>Simplicity:</b>Removing Complexity from system.Solution is to use <b>Abstraction</b> at every level</td></tr><tr><td><b>Evolvability(Extensibility):</b>Should be able to make changes in the future,unanticipated usecases should be able to handle efficiently</td></tr></tbody></table>||

|Functional Requirements|Non-Functional Requirements|
|-----------------------|---------------------------|
|1.What it should do|1.Security<br>2.Reliability<br>3.Compliance<br>4.Scalability<br>5.Compatibility<br>6.Maintainability| 
|2.Allowing data to be stored,retrieved,searched,Processed||

