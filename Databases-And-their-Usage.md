There are 3 types of Databases:<br>

Types of DB| Usage
--|--
Relational DB| --
Non-relational Db(Nosql DB)| --
Object-oriented DB|--

There are 3 types of Structured data:<br>

Types of Structures| Usage
---|---
i)Structured data| Data in pre-defined format rows, columns
ii)UnStructured data| Audio,Video,Images
iii)Semi-Structured data| Not formatted in conventional way. Ex such as email,graph,xml,json files 

There are 2 types of architectures <br>
Types of architectures | Usage
---|---
Active-Active| -
Active-Passive| -

Types of Nosql Database | Usage | Example
---|---|---
i)Document Database| | MongoDB,CouchDB
ii)Key-value Stores| |
iii)Column-oriented DB or Columnar DB| |
iv)Graph DB | |

Databases used within Netflix:<br>

Database Type|Type|Sql Type|Usage| Example | Note
---|---|---|---|---|---
Relational DB|OLTP|Relational DB|Transactions,Subscriptions,Taxes,Revenue|Mysql|
Cockrach DB|||Multi-region Active-Active architecture,Global Transactions,Data Pipeline||
Columnar DB|OLAP|NoSql DB|Analytics,<br> Useful when performing or loading only specific columns|BigQuery or Cassandra or <br>(AWS Redshift, Druid)|Use Partitioning Key,Cluster Key to query efficiently |
Key-Value DB|||Netflix Homepage, Personal Recommendations |EVCache on top of Memcached|
Wide-Column|||Video/Actor info,User data,Viewing history|Cassandra|
Time-Service DB|||Metrics Storage and aggregation|Atlas ,Prometheus(Grafana)|

Note : Cassandra can be used as a hybrid between Key-Value DB and Columnar DB<br>

<img src="https://github.com/VijayIndia/LearningRepository/assets/15185122/f6669465-5014-4a08-84e2-d3ed7cabcbfc" width="3700" height="800"/>