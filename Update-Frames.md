Frames is regularly updated with new features and improvements. See the `frames` constant in `buildSrc/src/main/java/Versions.kt` to check what Frames version youʼre using.

```kt
const val frames = "..."
```

Compare it to the latest version: ![](https://img.shields.io/github/v/release/jahirfiquitiva/Frames?label=%20). To update Frames, follow the steps listed in the section below. If a specific version is not present in the section below, all you have to do is change the value of the `frames` constant in `buildSrc/src/main/java/Versions.kt`. Remember not to skip versions. That is, if updating from 3.4.4 to 3.4.6, first update to 3.4.5, then to 3.4.6.

Keep in mind that when copying changes from a commit or set of commits linked in the section below, you can skip any edits made to `MyApp.kt` and `build.yml`.

## How to Update

### Frames 3.5.7

Copy all the changes from [this commit](https://github.com/jahirfiquitiva/Frames/commit/494bb12f2478cb9099f72cb20e60c45c18855eb9)

### Frames 3.5.6

Copy all the changes from [this commit](https://github.com/jahirfiquitiva/Frames/commit/dee286a4d788ac8100f013522dcc931bfb512b3a)

### Frames 3.5.5

Copy all the changes from [this commit](https://github.com/jahirfiquitiva/Frames/commit/a3231afe975466f9f2cdadef2200d6b911cf702a).

> The new files in assets are just for sample purposes. Feel free to ignore them or not include them.

### Frames 3.5.1

Copy all the changes from [this commit](https://github.com/jahirfiquitiva/Frames/commit/089977b9c985c4415ae93bf18217b990d60ee9b3).

And make sure to update the Gradle configuration in Android Studio like this:

<img width="512" src="https://user-images.githubusercontent.com/10360816/219970595-19f72a5d-8b5f-4c98-b7f6-502be994ca18.png" />

### Frames 3.5.0

Copy all the changes from [these commits](https://github.com/jahirfiquitiva/Frames/compare/95e85a4f0d08ee398b8dd536fefa70169a0faf60...2d64289f1dff3116afd44bb402923075b35399ee).

### Frames 3.4.9

We found an error in this release and therefore removed it. If youʼre updating from version 3.4.8 or older, skip version 3.4.9 entirely and see above for how to update to version 3.5.0. If you updated to version 3.4.9 while it was available, we recommend you update to version 3.5.0. See above for how to do so, but keep in mind that youʼve already applied most of the changes required. Youʼll only have to change `Versions.kt`.

### Frames 3.4.8

Copy all changes from [this commit](https://github.com/jahirfiquitiva/Frames/commit/95e85a4f0d08ee398b8dd536fefa70169a0faf60).

### Frames 3.4.7

Copy all changes from [this commit](https://github.com/jahirfiquitiva/Frames/commit/b967f8c0946670de9f0e823b6f0f59cd940bf387).

### Frames 3.4.6

Copy all changes from [this commit](https://github.com/jahirfiquitiva/Frames/commit/63c313ed851b4fc6fef869ed3aa2b91da78f1153). You can ignore the changes in the `.idea` folder.

### Frames 3.4.5

Copy all changes from [this commit](https://github.com/jahirfiquitiva/Frames/compare/a0b8d13f45dfaf4b472c93101eb34e40d6194d5c...51d3aae4f6a679799b2f50e2cabc35028c7a48ac).

### Frames 3.4.4

Copy all changes from [this commit](https://github.com/jahirfiquitiva/Frames/commit/4aee72f96964860aa8829092456c09cbef19329b).

### Frames 3.4.3

Copy all changes from [this commit](https://github.com/jahirfiquitiva/Frames/commit/dc4c60ce95b4b88de9e932873cbdc3f406582407).

### Frames 3.4.2

Copy all changes from [this comparison](https://github.com/jahirfiquitiva/Frames/compare/119c999759d5fb7ce589a36b8f55edfb149aefc2...6b4e1294c3cac48f0958304afaaf0c77335e32f4?diff=split).

### Frames 3.3.7

Copy all changes from [this commit](https://github.com/jahirfiquitiva/Frames/commit/f0c552df71c81cbbea61eda53e6b56abec791e09?diff=split).

### Frames 3.3.5

Copy all changes from [this commit](https://github.com/jahirfiquitiva/Frames/commit/2cb3bd741bcbe53a005fcc767b2148f629dc50aa?diff=split).

### Frames 3.3.4

Copy all changes from [this commit](https://github.com/jahirfiquitiva/Frames/commit/bd03d954b8bfa4d364afa72017e50645395d85cb?diff=split).

### Frames 3.3.3

Copy all changes from [this commit](https://github.com/jahirfiquitiva/Frames/commit/8b88a4b702117550e611c227f4e60a89717b877a).

### Frames 3.3.1

Copy all changes from [this commit](https://github.com/jahirfiquitiva/Frames/commit/132b7a02ecacc0208dc33c8ee497377616eca79e).

### Frames 3.2.1

Copy all changes from [this commit](https://github.com/jahirfiquitiva/Frames/commit/38add46116a4cc5208cfd7afcfdb083036b53f28).

### Frames 3.1.3

Copy all changes from [this commit](https://github.com/jahirfiquitiva/Frames/commit/f0a83268112b5c3f51f6fb47eddfc83fc9c9dff1).

### Frames 3.1.2:

Review the settings in `/app/src/main/res/values/dashboard_setup.xml`.

### Frames 3.0.4

Copy all changes from the following commits: [1](https://github.com/jahirfiquitiva/Frames/commit/53f144241f147d080e3b0c1cccedfdd44fda062d), [2](https://github.com/jahirfiquitiva/Frames/commit/cbd286fc5f33509b175abbcbb7985e3a10d5e270), [3](https://github.com/jahirfiquitiva/Frames/commit/af03c028124fb02678f425c152cdfba647c58b0a).

## Archive

If youʼre using Frames 2, see [here](https://rentry.co/qmxbf) for how to update. We recommend you switch to Frames 3.
