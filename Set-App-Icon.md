## Set Adaptive Icon
Adaptive Icons comprise two layers. 

> **New to Adaptive Icons?**  
[See the specs](https://developer.android.com/guide/practices/ui_guidelines/icon_design_adaptive.html) to get started.

### Set Foreground
Navigate to [_/app/src/main/res/drawable-v24_](https://github.com/jahirfiquitiva/Blueprint/blob/sample/app/src/main/res/drawable-v24).

+ If you’re using a vector drawable, overwrite _ic\_launcher\_foreground.xml_.
+ If you’re using an image, replace _ic\_launcher\_foreground.xml_ with _ic\_launcher\_foreground.png_.

### Set Background
Navigate to [_/app/src/main/res/drawable_](https://github.com/jahirfiquitiva/Blueprint/blob/sample/app/src/main/res/drawable).

+ If you’re using a vector drawable, overwrite _ic\_launcher\_background.xml_.
+ If you’re using an image, replace _ic\_launcher\_background.xml_ with _ic\_launcher\_background.png_.


## Set Legacy Icon
In _/app/src/main/res_, find five directories with the _mipmap-_ prefix. In each directory overwrite _ic\_launcher.png_ (standard app icon) and _ic\_launcher\_round.png_ (round app icon).

> **Note**  
The standard icon may be round.

Each directory houses icons of different dimensions:

| Directory Name | Icon Size |
|---|---|
| _mipmap-mdpi_ | 48 × 48 px |
| _mipmap-hdpi_ | 72 × 72 px |
| _mipmap-xhdpi_ | 96 × 96 px |
| _mipmap-xxhdpi_ | 144 × 144 px |
| _mipmap-xxxhdpi_ | 192 × 192 px |