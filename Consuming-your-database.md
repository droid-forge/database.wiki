Consuming you database is as easy as just calling methods from the custom database, An example in our [MainActivity](https://github.com/android-promise/database/blob/master/dbapp/src/main/java/promise/dbapp/MainActivity.kt)
```kotlin
 ...
override fun onPostCreate(savedInstanceState: Bundle?) {
    super.onPostCreate(savedInstanceState)
    val database = Database()
    database.allComplexModels(Result<SList<out ComplexModel>, Throwable>()
        .withCallBack {
          if (it.isNotEmpty()) {
            complex_values_textview.text = it.toString()
          } else complex_values_textview.text = "empty list"
        }
        .withErrorCallBack { complex_values_textview.text = it.message })

    clear_button.setOnClickListener {
      database.deleteAllAsync()
          .observeOn(AndroidSchedulers.mainThread())
          .subscribe {
            complex_values_textview.text = ""
          }
    }

  }
...
```
