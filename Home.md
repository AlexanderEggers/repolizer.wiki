## NOTE: Documentation is not up-to-date and the latest version 0.4.0 had some major changes! Updates coming soon. For now, use the example project to get an idea how to use the latest version.

Welcome to the repolizer wiki! This wiki is under construction and won't have information to most of the features of this library.

This introduction provides you with some basic knowledge to get started:

Repolizer's design has been created similar to the Retrofit and Room usage. Therefore you need to create interfaces that will represent your repositories and databases.

The repository includes the annotations GET, CUD, REFRESH, CACHE and DB. GET and CUD are related to their http codes. Every GET method will create a connection between the holder (like your viewmodel) and the database entries. The webservice will be used to update the database that will update this connection. Therefore REFRESH can be used to update the database entries after establishing the connection using the related GET method. The DB annotation can be used to create repository methods to change certain things inside the database. CACHE can be used to execute a small range of operations on the current saved cache. DB and CACHE require you to set an enum which defines the operation you can execute using the annotation. Optionally the DB annotation allows you to set a custom sql string. Keep in mind that certain operations require you to set a parameter using the DatabaseBody or SqlParameter annotation. For example the INSERT operation requires you to define an object which annotates the DatabaseBody which will be writtin inside the database.

The repository requires an entity field, a database field and a table name field.

**Important:** Any class that will be connected as an entity to a repository needs to include additional annotations which are required by Android Room. This includes the @Entitiy(tableName:String) annotation and the definition of the @PrimaryKey and @ColumnInfo. These annotations are used to define the database structure for this specific entity. **The table name which you define for the entity needs to be the same as it's related repository table name!**

Each repository has a cache system that uses two different values: maxCacheTime and maxFreshTime. maxCacheTime is the time that a specific cache will be stored inside the database. maxFreshTime is used to define a time from when the webservice will start trying to retrive new data from the server. If that is not possible it will use the cache as long as the maxCacheTime is not reached. These values can be defined for every GET method.

Each repository method has a specific rule regarding the return value. 

* **\@GET annotation:** requires either LiveData\<ENTITY\> or LiveData\<List\<ENTITY\>\>. This can be adjusted using the GET annotation and defining the getAsList field (default = true). ENTITY stands for the class which you have defined inside the Repository annotation using the entity field.
* **\@REFRESH annotation:** requires a LiveData\<Boolean\>
* **\@CUD annotation:** requires a LiveData\<String\>
* **\@DB annotation:** requires a LiveData\<Boolean\> or void
* **\@CACHE annotation:** requires a LiveData\<Boolean\> or void

Here's an example for a repository:

```kotlin
@Repository(entity = DemoModel::class, database = DemoDatabase::class, tableName = "demo_table")
interface DemoRepository {

    @GET(url = "myUrl/moreUrlStuff")
    fun getData(@UrlQuery("apiKey") apiKey: String,
                @UrlQuery("q") myQuery: String): LiveData<List<DemoModel>>
}
```
The database requires certain information inside it's annotation. That includes it's file name, migration strategies, JournalMode and more. You can use @Database, @Migration and @TypeConverter for that.

Here's an example for a database:

```kotlin
@Database(name = "DemoDatabase", type = DatabaseType.PERSISTENT, version = 1)
@TypeConverter(value = [Converter::class])
@Migration(migrationType = MigrationType.DEFAULT)
interface DemoDatabase
```