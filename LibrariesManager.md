# LibrariesManager

`com.jordansamhi.androspecter.files.LibrariesManager` is the legacy classifier
using package prefixes from the bundled `libraries.txt` resource. It identifies
known prefixes; it does not establish code ownership or detect every library.
Its result is independent of Soot's application-class flag.

## Prefer configurable filtering for new inspections

Inside an open `AndroidAnalysis analysis`, this method-body snippet opts into the
bundled list. The imports belong at the top of your source file:

```java
import com.jordansamhi.androspecter.inspection.Inspection;
import com.jordansamhi.androspecter.inspection.LibraryFilter;
import soot.SootClass;

analysis.inspect(Inspection.builder()
    .classes(SootClass::isApplicationClass)
    .excludeLibraries(LibraryFilter.knownLibraries())
    .onClass(clazz -> System.out.println(clazz.getName()))
    .build());
```

For a caller-defined policy, use `LibraryFilter.packages("androidx", "com.vendor")`
or `LibraryFilter.from(predicate)`. See [Call graphs and inspection](Call-graphs-and-inspection).

Existing code can call `LibrariesManager.v().isLibrary(clazz)` with a live
`SootClass` from its current analysis. `getFile()` is a protected implementation
hook, not a public API for selecting a custom file.
