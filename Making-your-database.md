The database expects a list of tables to be registered with it, In our example, the ComplexModelTable.
If you want to utilize rxJava in your queries, extend from [ReactiveDatabase](https://github.com/android-promise/database/blob/master/promisedb/src/main/java/promise/db/ReactiveDatabase.java) otherwise extend from [FastDatabase](https://github.com/android-promise/database/blob/master/promisedb/src/main/java/promise/db/FastDatabase.java)
# [Database](https://github.com/android-promise/database/blob/master/dbapp/src/main/java/promise/dbapp/model/Database.kt)
```kotlin

class Database : ReactiveDatabase(name, version, null, null) {
  /**
   *
   */
  private val compositeDisposable: CompositeDisposable by lazy { CompositeDisposable() }
  /**
   * @return
   */
  override fun onTerminate(): CompositeDisposable {
    return compositeDisposable
  }

  /**
   *
   * @param database
   * @param oldVersion
   * @param newVersion
   * @return
   */
  override fun onUpgradeDatabase(database: SQLiteDatabase?, oldVersion: Int, newVersion: Int) {

  }


  /**
   *
   * @return
   */
  override fun tables(): List<Table<*, in SQLiteDatabase>> = List.fromArray(complexModelTable)

  fun allComplexModels(result: Result<SList<out ComplexModel>, Throwable>) {
    compositeDisposable.add(readAllAsync(complexModelTable)
        .subscribeOn(Schedulers.from(Promise.instance().executor()))
        .observeOn(AndroidSchedulers.mainThread())
        .subscribe({ list ->
          if (list.isEmpty())
            saveSomeComplexModels(Result<Boolean, Throwable>()
                .withErrorCallBack { allComplexModels(result) }
                .withErrorCallBack {
                  result.error(it) }) else
            result.response(SList(list))

        }, {
          result.error(it)
        }))
  }

  private fun saveSomeComplexModels(result: Result<Boolean, Throwable>) {
    compositeDisposable.add(saveAsync(SList(ComplexModel.someModels()), complexModelTable)
        .subscribeOn(Schedulers.from(Promise.instance().executor()))
        .observeOn(Schedulers.from(Promise.instance().executor()))
        .subscribe({
          result.response(it)
        }, {
          result.error(it)
        }))
  }

  override fun deleteAllAsync(): Maybe<Boolean> =
      super.deleteAllAsync().subscribeOn(Schedulers.from(Promise.instance().executor()))

  companion object {
    const val name = "complex_db_name"
    const val version = 1
    private val complexModelTable: ComplexModelTable by lazy { ComplexModelTable() }
  }
}
```
The tables are registered with the following method of the database
```kotlin
override fun tables(): List<Table<*, in SQLiteDatabase>> = List.fromArray(complexModelTable)
```
> For better performance, always initialize your tables lazily as static fields
```kotlin
 companion object {
    const val name = "complex_db_name"
    const val version = 1
    private val complexModelTable: ComplexModelTable by lazy { ComplexModelTable() }
  }
```