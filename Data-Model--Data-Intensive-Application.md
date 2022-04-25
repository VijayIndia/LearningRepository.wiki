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
|One-to-One Mapping||
|One-to-Many Mapping|One User is associated to multiple jobs or education(i.e When jobs or education is only a string i.e (not a link or a reference page))|
|Many-to-One Mapping|Multiple People are associated to Each City or Each Company.Ex: Many people are associated to Greater Seattle area |
|Many-to-Many Mapping|One Users profile has recommendations from multiple other users and also multiple users are recommended by one user|

There are 3 kinds of data Models:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Relational Model<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Document Model<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)Graph-based Model<br>

# Relational Model:<br>
**Evolution of Databases:**<br>
|Database Name|Years|
|-------------|--|
|Network Model|1970's|
|Hierarchical Model|1980's|
|Object Databases|1980's|
|Xml Databases|2000's|

Relational Databases overweighed all these databases because it provided an abstraction of its implementation behind a cleaner interface.All other databases wanted the developer to concentrate on the internal implementation.<br>

To avoid Duplicates, data is split and store across multiple tables and connected by foreign key is called **Normalization**.<br>

For Linkedin CaseStudy, Relational model provides 3 different ways to store data:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Store data in Normalized form,so that duplicate data is avoided.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Store data as Xml or Json format.Xml format is supported by Oracle,Mssql,PostgreSql. Json format is supported by Mysql, PostgreSql.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)Encode json document data and store it in a text column.The disadvantage with this option is data can't be used for querying or searching purpose.


### Problems with Relational Models:<br>
i)OOP languages  requires an additional translation layer while retrieving data from relational models such as Tables,rows.Eventhough ORM tries to reduce the difference in translation layer upto certain extent.<br> 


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

**Advantages:**<br>
i)Json document model prevents the translation layer between application code and Storage layer.<br> 

Disadvantages:<br>
i)Many-to-One relationship doesn't fit in document model. Ex:  Many People are associated to a single city(id).Using Cities id instead of cityNames , because using Userdefined cityName is not suitable for .so we needed a way to know id is pointing to which city.<br>

Neutral:
i)There is a lack of Schema for Json Documents which has its own advantages and disadvantages.<br>

ii)

  
