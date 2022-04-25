**Data Models:**<br>
Data Models plays an important role in the way we think about the problem that we are solving.<br>

There are different kind of relationships exist between Data. They are:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)One-to-One Mapping<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)One-to-Many Mapping<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)Many-to-One Mapping<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iv)Many-to-Many Mapping<br>

## LinkedIn CaseStudy:<br>
Linkedin displays the following in home page<br> 
&nbsp;&nbsp;&nbsp;&nbsp;i)Users Summary details<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii)Multiple places of Education and Educational institutions should be provided as Link<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii)Multiple places of Work and Working Companies should be provided as Link<br>
 
Here for IndustryId , Greater Seattle area (meaningful name to humans) is stored in only 1 place and we are using numbersId(it has meaning only within database and not meaningful for humans)everywhere as its duplicated in all the reference tables because if there is a change in that location name , we need to make changes only in 1 place instead of all the reference tables.In such a way Many people are working in 1 location(1 id)(i.e Many-to-one Mapping)<br>

<img width="829" alt="LinkedinCaseStudy" src="https://user-images.githubusercontent.com/15185122/164998758-0afff923-68dc-461a-a0f7-c770a3f50138.png">

Based on the above requirements we have the following data association need:  

|DataType Mapping||
|----------------|----|
|One-to-One Mapping|Not a problem|
|One-to-Many Mapping|One User is associated to multiple jobs or education(i.e When jobs or education is only a string i.e (not a link or a reference page))|
|Many-to-One Mapping|Multiple People are associated to Each City or Each Company.Ex: Many people are associated to Greater Seattle area |
|Many-to-Many Mapping|One Users profile has recommendations from multiple other users and also multiple users are recommended by one user|

There are 3 kinds of data Models:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Relational Model<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Document Model<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)Graph-based Model<br>

# Relational Model:<br>
**Evolution of Databases:**<br>
|Database Name|Years||Language|
|-------------|--|-----|------|
|Hierarchical Model|1980's|DataStorage was Similar to Document databases today which was good with one-to-Many relationship and facing issues with Many-to-Many and joins.It was replaced by relational and network model|Imperative Language(Programming Language kind)|
|Network Model|1970's|It supported one-to-many and many-to-many relationships, where many-to-many was supported by pointing the references through pointers and graph is kind of datastructure used|Imperative Language(Programming Language kind)|
|Object Databases|1980's||Imperative Language(Programming Language kind)|
|Xml Databases|2000's||Imperative Language(Programming Language kind)|
|Relational Database||It uses Query Optimizer which takes care of indexing and access paths are identified by it. Nothing manual needs to be done |Declarative Language(Like html)|
|Document Database|It uses an improved structure(json structure) over hierarchical & network models , also it overcomes the disadvantage of hierarchical & network model for many-to-one and many-to-many models by making followup read queries or joins and it doesn't follow the access path model of the 70's ||Imperative Language whereas MongoDB has added support for Declarative query named 'aggregation Pipeline'|
|MapReduce Querying|||Mix of Imperative and Declarative language|

Relational Databases overweighed all these databases because it provided an abstraction of its implementation behind a cleaner interface.All other databases wanted the developer to concentrate on the internal implementation.<br>Relational Model uses **Declarative Language** which is similar to relational Algebra which is passed to Query Optimizer(Engine) for getting the result.The advantage of using Declarative language is it has its own control logic and its much faster as it implements its own parallelization<br>


To avoid Duplicates, data is split and store across multiple tables and connected by foreign key is called **Normalization**.<br>

For Linkedin CaseStudy, Relational model provides 3 different ways to store data:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Store data in Normalized form,so that duplicate data is avoided.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Store data as Xml ,Json format,Mongo Db's BSON format .Xml format is supported by Oracle,Mssql,PostgreSql. Json format is supported by Mysql, PostgreSql.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)Encode json document data and store it in a text column.The disadvantage with this option is data can't be used for querying or searching purpose.


|Applications of Document Model| Suggested/Not Suggested to use|Example|
|------|-------|------------|
|Highly interconnected data|Suggested|Less suggested as Graph Model is more appropriate||

# Document Model:
**Need for NoSql:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Scalability better than relational database<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Specialized query operations not supported by relational model<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)Overcome restrictiveness of relational schemas<br>

|DataType Mapping|Advantage/Disadvantage|
|----|----|
|One-to-Many|Json representation is best suited as it has better locality instead of multi-table schema where it can be located at a single place.|
|Many-to-One| This relationship doesn't fit in document model. As normalized data , as said above we are using reference industryid everywhere, so inorder to fetch the industry Location name we either need to make a separate DB call or keep the id to Location mapping in application code as enum |
|Many-to-Many|This can be achieved by the below diagram where each dotted rectangle refers to a document(i.e 2 documents) but the reference to organizations,schools,other users requires joins when queried |

<img width="829" alt="Many_to_Many" src="https://user-images.githubusercontent.com/15185122/165008900-01b3d0cd-c538-4129-affa-e8f21873daa5.png">

|Applications of Document Model| Suggested/Not Suggested to use|Example|
|------|-------|------------|
|Only One-to-Many relationship exists|Suggested||
|Shredding a document like structure into multiple tables|Not Suggested|Ex:Positions ,Education and Contact-info are seperate tables|
|Referring a nested item in document|Suggested until its not too deeply nested||
|Analytics Application| Suggested as Many-to-Many relationship is not needed for metrics purpose||
|Many-to-Many relationship |Not suggested|As it requires de-Normalizing data, requires multiple DB calls,Making Application code complex and slowness due to multiple calls|

Disadvantages:<br>
i)Many-to-One relationship doesn't fit in document model. Ex:  Many People are associated to a single city(id).Using Cities id instead of cityNames , because using Userdefined cityName is not suitable for .so we needed a way to know id is pointing to which city.<br>

### Relational Vs Document Model

|Relational Model|Document Model|
|----------------|--------------|
|i)OOP languages requires an additional translation layer while retrieving data from relational models such as Tables,rows.Eventhough ORM tries to reduce the difference in translation layer upto certain extent.|i)Json document model prevents the translation layer between application code and Storage layer.DataModel design is similar to the datastructure used by the application|
|ii)Data is splitted and stored for Normalization.<br>Google's Spanner database ,Oracles multi-table index cluster tables,column-family concept in BigData model(used in cassandra) manages locality  |ii)Better performance due to locality as data is present in a single place|
|iii)Better support for Many-to-One & Many-to-Many relationships<br>|iii)Requires additional DB call or maintain the id-value mapping in application code|
|iv)Restricted Relational Schema model|Schema Flexibility|
|v)It follows **Schema-on-write** where schema validation happens when data is written in DB whenever there is a change in attribute it requires an Alter query to change schema and update query to update all the rows which creates a performance impact | v) It follows **Schema-on-read** where schema validation happens during read.<br>old Document fields:name<br>new Document fields:firstName,lastName(name is replaced with these fields)<br> As there is a conflict in the attibutes present in old Document and new Document. As they contain different fields.This conflict can be handled from application code while reading the document <br>`if (user && user.name && !user.first_name) {`<br>  `// Documents written before Dec 8, 2013 don't have first_name`<br>  `user.first_name = user.name.split(" ")[0];`<br>`}`|
|Schema-on-write is advantageous when all records are expected to have the same structure|Schema-on-read is advantageous when different types of objects are present in a single table as when each object type can't be put in its own table.<br>| 
||Schema-on-read is also advantageous when Structure of data is determined by external system and we don't have any control and it can change any time.|
|Better Support for joins|RethinkDB supports relational like joins, MongoDB drivers resolve database references like client-side join| 

**Graph Data Model:**

|Applications of Document Model| Suggested/Not Suggested to use|Example|
|------|-------|------------|
|Highly interconnected data|Suggested||