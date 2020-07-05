The package name is an internal namespace for your code like _com.example.app_. This is used to resolve relative class names, among other things. It isn’t shown to users.

# Add a Package
Right-click on [_/app/src/main/kotlin_](https://github.com/jahirfiquitiva/Blueprint/tree/sample/app/src/main/kotlin) and select _New_ → _Package_. Name and create your package:
+ Segments are separated with full stops.
+ In segments, only alphanumeric characters and underscores are allowed.

Segments are translated to directories, so _com.example.app_ becomes _.../com/example/app_ in the file tree.

# Move Files to the Package
Expand _/app/src/main/kotlin/dev/jahir/blueprint/app_ (that’s _dev.jahir.blueprint.app_—the default package) and cut all four files located inside. Paste these in your package and delete the default package directory.

# Connect the Package
[_/app/src/main/AndroidManifest.xml_](https://github.com/jahirfiquitiva/Blueprint/blob/sample/app/src/main/AndroidManifest.xml) contains a `package` attribute:

```xml
package="dev.jahir.blueprint.app">
```

Edit this so it matches your package name.