The package name is an internal namespace for your code such as _com.example.app_.

## Add a Package

Right-click on _/app/src/main/kotlin_ and select _New_ → _Package_. Name the package:

- Segments are separated with full stops.
- In segments, only alphanumeric characters and underscores are allowed.

> **Note**  
> Segments are translated to directories, so _com.example.app_ becomes _.../com/example/app_.

## Move Files to the Package

Expand _/app/src/main/kotlin/dev/jahir/frames/app_ (that’s _dev.jahir.frames.app_—the default package) and cut all four files located inside. Paste these in your package and delete the default package directory.

## Connect the Package

Edit `package` in _/app/src/main/AndroidManifest.xml_ to connect the newly created package.

```xml
package="dev.jahir.frames.app">
```

> **Note**  
> In case of issues, select _File_ → _Invalidate Caches_, check _Clear file system cache and local history_, and click _Invalidate and Restart_.