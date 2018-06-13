You should use this annotation if you want to retrieve something from a specific web source. On the surface your method can either return a single or list object. This object will be wrapped inside a livedata object that represents an active connection to your database. Internally the annotated mehod will call your provided url and updates the database. Due to the update to the database, your active livedata object will inform you about this change. If you want to learn more about livedata and that connection implementation, you can read this on [this article][1] Google published.

Here's an example in how to use the GET annotation:
```kotlin
@GET(url = "myUrl/moreUrlStuff")
fun getData(@UrlQuery("apiKey") apiKey: String,
            @UrlQuery("q") myQuery: String): LiveData<List<DemoModel>>
}
```

The GET annotation includes multiple fields that are all optional:

- **url: String** = Defines the URL the webservice will call to download data from. Not using the field results in only retriving the current content from the database which is saved inside the provided tableName from the \@Repository annotation. This url can include placeholder which can be replaced with the @UrlParameter(String) annotation. The string inside this annotation defines the part of the url which acts as a placeholder. The placeholder inside your url always must have a double point at it's beginning, like: 

```kotlin
@GET(url = "myUrl/:myplaceholder/page")
fun getData(@UrlParameter("myplaceholder") placeholder: String): LiveData<List<DemoModel>>
```

- **getAsList: Boolean** = This field defines if you expect a LiveData\<List\<ENTITY\>\> or LiveData\<ENTITY\>. The ENTITY is the class that you defined for the field 'entity' inside the \@Repository annotation. Make sure that your querySql is only returning one object, else the database might throw exceptions. The **default value** for the field getAsList is **true**.

- querySql: String 
- deleteSql: String
- maxCacheTime: Long
- maxFreshTime: Long
- requiresLogin: Boolean
- showProgress: Boolean
- onConflictStrategy: OnConflictStrategy

[1]: https://developer.android.com/jetpack/docs/guide