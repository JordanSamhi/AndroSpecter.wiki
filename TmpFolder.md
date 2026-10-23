# TmpFolder

`com.jordansamhi.androspecter.TmpFolder` exposes the JVM's `java.io.tmpdir` property:

```java
import com.jordansamhi.androspecter.TmpFolder;

String temporaryDirectory = TmpFolder.v().get();
```

This method-body snippet reads a path. It does **not** create, reserve, or clean up
an analysis-specific directory. If your application needs one, create and manage
it explicitly with Java's file APIs, for example `Files.createTempDirectory(...)`.
The single-argument [AndroZooUtils](AndroZooUtils) constructor uses this default
location; supply an explicit download directory when using a batch worker.
