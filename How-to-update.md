## How to update?

Updating is pretty easy. You just need to upgrade Frames library version.

To do it, go to the `build.gradle` file inside `app` folder.

Then look for these lines:
```gradle
compile('me.jahirfiquitiva:Frames:{latest version}@aar') {
        transitive = true
    }
```

Replace `{latest version}` with the last version code from [![JitPack](https://jitpack.io/v/jahirfiquitiva/Frames.svg)](https://jitpack.io/#jahirfiquitiva/Frames)