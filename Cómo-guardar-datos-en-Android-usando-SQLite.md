# Cómo guardar datos en Android usando SQLite
 
> **Fuente oficial:** [developer.android.com – Guardar datos con SQLite](https://developer.android.com/training/data-storage/sqlite?hl=es-419)
 
## ¿Qué es SQLite y para qué sirve en Android?
 
SQLite es una base de datos que vive directamente dentro de tu app. No necesitas un servidor externo ni conexión a internet. Es perfecta cuando quieres guardar información **estructurada** que se repite, como:
 
- Listas de contactos
- Historial de compras
- Notas o tareas del usuario
Android guarda esta base de datos en una carpeta privada de tu app, así que otros usuarios y otras apps **no pueden acceder a ella**.
 
---
 
## Paso 1 – Definir el esquema (la estructura de tu base de datos)
 
Antes de crear la base de datos, hay que definir cómo se va a organizar. Para eso se usa una **clase contrato**: una clase con constantes que guardan los nombres de las tablas y columnas.
 
**¿Por qué usar una clase contrato?**  
Porque si algún día necesitas cambiar el nombre de una columna, solo lo cambias en un lugar y se actualiza en todo el código automáticamente.
 
```kotlin
object FeedReaderContract {
    object FeedEntry : BaseColumns {
        const val TABLE_NAME = "entry"
        const val COLUMN_NAME_TITLE = "title"
        const val COLUMN_NAME_SUBTITLE = "subtitle"
    }
}
```
 
Es como el "plano arquitectónico" de tu base de datos.
 
---
 
## Paso 2 – Crear la base de datos con `SQLiteOpenHelper`
 
Una vez que tienes el esquema, necesitas una clase que se encargue de **crear y mantener** la base de datos. Para eso existe `SQLiteOpenHelper`.
 
Primero las instrucciones SQL:
 
```kotlin
private const val SQL_CREATE_ENTRIES =
    "CREATE TABLE ${FeedEntry.TABLE_NAME} (" +
    "${BaseColumns._ID} INTEGER PRIMARY KEY," +
    "${FeedEntry.COLUMN_NAME_TITLE} TEXT," +
    "${FeedEntry.COLUMN_NAME_SUBTITLE} TEXT)"
 
private const val SQL_DELETE_ENTRIES =
    "DROP TABLE IF EXISTS ${FeedEntry.TABLE_NAME}"
```
 
Luego creas la clase que hereda de `SQLiteOpenHelper`:
 
```kotlin
class FeedReaderDbHelper(context: Context) :
    SQLiteOpenHelper(context, DATABASE_NAME, null, DATABASE_VERSION) {
 
    override fun onCreate(db: SQLiteDatabase) {
        db.execSQL(SQL_CREATE_ENTRIES)
    }
 
    override fun onUpgrade(db: SQLiteDatabase, oldVersion: Int, newVersion: Int) {
        db.execSQL(SQL_DELETE_ENTRIES)
        onCreate(db)
    }
 
    companion object {
        const val DATABASE_VERSION = 1
        const val DATABASE_NAME = "FeedReader.db"
    }
}
```
 
Y para usarla en tu Activity o Fragment:
 
```kotlin
val dbHelper = FeedReaderDbHelper(context)
```
 
---
 
## Paso 3 – Insertar datos (CREATE)
 
Para agregar una fila nueva a la tabla, usas `ContentValues` (básicamente un mapa de columna → valor) y el método `insert()`.
 
```kotlin
val db = dbHelper.writableDatabase
 
val values = ContentValues().apply {
    put(FeedEntry.COLUMN_NAME_TITLE, "Mi artículo")
    put(FeedEntry.COLUMN_NAME_SUBTITLE, "Un subtítulo cualquiera")
}
 
val newRowId = db?.insert(FeedEntry.TABLE_NAME, null, values)
```
 
- Si la inserción fue exitosa, `insert()` devuelve el **ID** de la fila nueva.
- Si algo salió mal, devuelve **-1**.
---
 
## Paso 4 – Leer datos (READ)
 
Para consultar datos, usas el método `query()`. Los resultados llegan en un objeto llamado `Cursor`, que funciona como un puntero que recorre fila por fila.
 
```kotlin
val db = dbHelper.readableDatabase
 
val projection = arrayOf(
    BaseColumns._ID,
    FeedEntry.COLUMN_NAME_TITLE,
    FeedEntry.COLUMN_NAME_SUBTITLE
)
 
val selection = "${FeedEntry.COLUMN_NAME_TITLE} = ?"
val selectionArgs = arrayOf("Mi artículo")
val sortOrder = "${FeedEntry.COLUMN_NAME_SUBTITLE} DESC"
 
val cursor = db.query(
    FeedEntry.TABLE_NAME,
    projection,
    selection,
    selectionArgs,
    null,
    null,
    sortOrder
)
 
val itemIds = mutableListOf<Long>()
with(cursor) {
    while (moveToNext()) {
        val itemId = getLong(getColumnIndexOrThrow(BaseColumns._ID))
        itemIds.add(itemId)
    }
}
cursor.close()
```
---
 
## Paso 5 – Actualizar datos (UPDATE)
 
Usa `update()` para modificar un registro existente, que combina `ContentValues` con una cláusula WHERE.
 
```kotlin
val db = dbHelper.writableDatabase
 
val values = ContentValues().apply {
    put(FeedEntry.COLUMN_NAME_TITLE, "Título actualizado")
}
 
val selection = "${FeedEntry.COLUMN_NAME_TITLE} LIKE ?"
val selectionArgs = arrayOf("Mi artículo")
 
val count = db.update(
    FeedEntry.TABLE_NAME,
    values,
    selection,
    selectionArgs
)
```
 
`update()` devuelve el **número de filas** que fueron modificadas.
 
---
 
## Paso 6 – Eliminar datos (DELETE)
 
Para borrar filas, tenemos que usar `delete()` con los mismos argumentos de selección que en `query()`.
 
```kotlin
val selection = "${FeedEntry.COLUMN_NAME_TITLE} LIKE ?"
val selectionArgs = arrayOf("Mi artículo")
 
val deletedRows = db.delete(FeedEntry.TABLE_NAME, selection, selectionArgs)
```
 
`delete()` devuelve el **número de filas eliminadas**.
 
---
 
## Paso 7 – Cerrar la conexión correctamente
 
Mantener la base de datos abierta todo el tiempo que la necesitas es más eficiente que abrirla y cerrarla cada vez. Lo ideal es cerrarla cuando la Activity se destruye:
 
```kotlin
override fun onDestroy() {
    dbHelper.close()
    super.onDestroy()
}
```

---
 
## Depurar tu base de datos
 
El SDK de Android trae una herramienta de consola llamada `sqlite3` que te permite explorar el contenido de tus tablas directamente desde la terminal con `adb shell`. Muy útil para verificar que los datos se están guardando correctamente durante el desarrollo.
