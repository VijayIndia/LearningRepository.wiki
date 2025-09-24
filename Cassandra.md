# Create:
i)Using Prepared Statement "insert into table values using timestamp" feature which will make sure that only new records are inserted in cassandra table<br>
ii)Cassandra Tables When Read ops/s and Write ops/s are dependent on Cluster size and CPU. If Write is higher and CPU is throttling then Read operation might be affected.<br>
iii)Using Spark JavaRDD for Cassandra write using Prepared Statement to achieve "using timestamp", javaRDD.forEachPartition()<br>
iv)Cassandra Replicates data in Near RealTime (NRT), so its always better to write to 1 Node and replication will be automatically taken care.<br>

# Read:

# Search:
i)You can Partition by only 1 Column and So you can search that entire table by only 1 column<br>
ii)Using Allow Filtering to bypass that , but it will take entire table search which is not recommended<br>
iii)Inorder to know Cassandra Data Rowscount , it needs the entire data to be loaded in memory which is not possible so getting rows count by using datastax dsbulk library<br>
iv)Cassandra Read Operation is in microseconds , faster than most of the DB's<br>

# Delete: 
i)Its recommended to Truncate the table instead of deleting<br>
ii)Hard Deleting a record in Cassandra is not , as it will create Tombstone and its difficult to maintain<br>

