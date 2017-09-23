## Importing the project to Android Studio

**How to import Frames project into Android Studio**
- Download the project from Github Page by using `clone or download` button located under `code` tab. Or just click [this link](https://github.com/jahirfiquitiva/Frames/archive/sample.zip)
- Unzip the master project and put into desired directory.
- Open Android Studio and open previously downloaded project.

## Changing the app's package.

- Expand following directories `/app/src/kotlin`.
- Right click on `kotlin` directory.
- Choose `new > package`.
- Enter your package name into the window eg. `com.package.name`.
- From expanded default package directory `jahirfiquitiva/apps/frames/sample/` select both `HomeActivity.kt` and `FirebaseService.kt` and cut them (using ctrl+x).
- Paste these files into your own package directory.
- Delete default (now empty) package directory.