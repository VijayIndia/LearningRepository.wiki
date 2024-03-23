# Traditional Database:

Types of Traditioanl databases|Explanation|Usage|Failure scenarios
--|--|--|--
Master - Slave model| Write - Master <br> Read - Multiple Slave DB(get copies from Master DB)<br> |Its used for read heavy applications|Master DB goes offline,then choosing the replacement master is difficult.They use Multi-masters and circular replication to resolve this<br>

# NoSql Database:

Nosql DB is suggested when <br>
&emsp;&emsp;&emsp;i)Super low-latency is required<br>
&emsp;&emsp;&emsp;ii)Data is unstructured or no relational data<br>
&emsp;&emsp;&emsp;iii)Only need to Serialize or deserialize data<br>
&emsp;&emsp;&emsp;iv)Store Massive amounts of data<br>


Types of Nosql DB|Example|Sample
--|---|--
Key-Value stores|-|-
Graph Stores|-|-
Column Stores|-|-
Document Stores|-|-
