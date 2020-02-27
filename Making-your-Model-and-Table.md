# Model
A model is a record that is stored in a table in the database, A sample [ComplexModel class](https://github.com/android-promise/database/blob/master/dbapp/src/main/java/promise/dbapp/model/ComplexModel.kt) referenced below

```kotlin
class ComplexModel constructor() : SModel() {

  var intVariable: Int? = null

  var floatVariable: Float? = null

  var doubleVariable: Double? = null

  var stringVariable: String? = null
  ...
}
```
This models must extend from [SModel class](https://github.com/android-promise/database/blob/master/promisedb/src/main/java/promise/model/SModel.java)  and be parcelable

# Table
A table is a functional class that has methods that manipulate models in the database
A sample [ComplexModelTable class](https://github.com/android-promise/database/blob/master/dbapp/src/main/java/promise/dbapp/model/ComplexModelTable.kt) will manipulate the [ComplexModel](https://github.com/android-promise/database/blob/master/dbapp/src/main/java/promise/dbapp/model/ComplexModel.kt) within the database.
```kotlin

class ComplexModelTable : Model<ComplexModel>() {
  /**
   * @return
   */
  override fun getName(): String = "name_of_complex_model_table"

  /**
   * gets all the columns for this model from the child class for creation purposes
   * see [.onCreate]
   *
   * @return list of columns
   */
  override fun getColumns(): List<Column<*>> {
   return List.fromArray(intVariableColumn, floatVariableColumn, doubleVariableColumn, stringVariableColumn)
  }

  override fun deserialize(e: Cursor): ComplexModel = ComplexModel().apply {
    intVariable = e.getInt(intVariableColumn.index)
    floatVariable = e.getFloat(floatVariableColumn.index)
    doubleVariable = e.getDouble(doubleVariableColumn.index)
    stringVariable = e.getString(stringVariableColumn.index)
  }

  override fun serialize(t: ComplexModel): ContentValues = ContentValues().apply {
    put(intVariableColumn.name, t.intVariable)
    put(floatVariableColumn.name, t.floatVariable)
    put(doubleVariableColumn.name, t.doubleVariable)
    put(stringVariableColumn.name, t.stringVariable)
  }

  companion object {

    fun id() = id

    val intVariableColumn: Column<Int> = Column("int", Column.Type.INTEGER.NOT_NULL(), 1)
    val floatVariableColumn: Column<Float> = Column("float", Column.Type.INTEGER.NOT_NULL(), 2)
    val doubleVariableColumn: Column<Double> = Column("double", Column.Type.INTEGER.NOT_NULL(), 3)
    val stringVariableColumn: Column<String> = Column("string", Column.Type.INTEGER.NOT_NULL(), 4)

  }
}
```
Each table should extend [Model Class](https://github.com/android-promise/database/blob/master/promisedb/src/main/java/promise/db/Model.java) class or implement [Table Interface](https://github.com/android-promise/database/blob/master/promisedb/src/main/java/promise/db/Table.java)
A table also exposes columns that will be created in it in the database,
```kotlin
 override fun getColumns(): List<Column<*>> {
   return List.fromArray(intVariableColumn, floatVariableColumn, doubleVariableColumn, stringVariableColumn)
  }
```
It also provides a name for it in the database
```kotlin
override fun getName(): String = "name_of_complex_model_table"
```

It also overrides methods that will serialize and deserialize the model
## Serialization
converting the model into content values for save and update operations
```kotlin
  override fun serialize(t: ComplexModel): ContentValues = ContentValues().apply {
    put(intVariableColumn.name, t.intVariable)
    put(floatVariableColumn.name, t.floatVariable)
    put(doubleVariableColumn.name, t.doubleVariable)
    put(stringVariableColumn.name, t.stringVariable)
  }
``` 
## Deserialization
creating the model from a cursor for read operations
```kotlin
override fun deserialize(e: Cursor): ComplexModel = ComplexModel().apply {
    intVariable = e.getInt(intVariableColumn.index)
    floatVariable = e.getFloat(floatVariableColumn.index)
    doubleVariable = e.getDouble(doubleVariableColumn.index)
    stringVariable = e.getString(stringVariableColumn.index)
  }
```
> Note for better performance, the columns should be initialized as static fields
```kotlin
companion object {

    fun id() = id

    val intVariableColumn: Column<Int> = Column("int", Column.Type.INTEGER.NOT_NULL(), 1)
    val floatVariableColumn: Column<Float> = Column("float", Column.Type.INTEGER.NOT_NULL(), 2)
    val doubleVariableColumn: Column<Double> = Column("double", Column.Type.INTEGER.NOT_NULL(), 3)
    val stringVariableColumn: Column<String> = Column("string", Column.Type.INTEGER.NOT_NULL(), 4)

  }
```
> id is a static column for primary key initialized in the base class