``` kotlin
fun execute(cmd: String, parse: (String) -> String?): List<String> {
    SELog.i(TAG, "execute = $cmd")
    val data = ArrayList<String>()
    val runtime = Runtime.getRuntime()
    var reader: BufferedReader? = null
    try {
        val process = runtime.exec(cmd)
        reader = process.inputStream.bufferedReader()
        var line = reader.readLine()
        while (line != null) {
            SELog.i(TAG, "line = $line")
            val result = parse(line)
            if (!result.isNullOrEmpty()) {
                data.add(result)
            }
            line = reader.readLine()
        }
    } catch (e: Exception) {
        SELog.e(TAG, "cmd execute error", e)
    } finally {
        reader?.close()
    }
    return data
}

```