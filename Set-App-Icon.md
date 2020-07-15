## Set Adaptive Icon

Adaptive Icons comprise two layers.

> **New to Adaptive Icons?**  
> [See the specs](https://developer.android.com/guide/practices/ui_guidelines/icon_design_adaptive.html) to get started.

### Set Foreground

Navigate to _/app/src/main/res/drawable-v24_.

- If you’re using a vector drawable, overwrite _ic_launcher_foreground.xml_.
- If you’re using an image, replace _ic_launcher_foreground.xml_ with _ic_launcher_foreground.png_.

### Set Background

Navigate to _/app/src/main/res/drawable_.

- If you’re using a vector drawable, overwrite _ic_launcher_background.xml_.
- If you’re using an image, replace _ic_launcher_background.xml_ with _ic_launcher_background.png_.

## Set Legacy Icons

In _/app/src/main/res_, find five directories with the _mipmap-_ prefix. In each directory overwrite _ic_launcher.png_ (standard app icon) and _ic_launcher_round.png_ (round app icon).

> **Note**  
> The standard icon may be round.

Each directory houses icons of different dimensions:

| Directory Name   | Asset Size   |
| ---------------- | ------------ |
| _mipmap-mdpi_    | 48 × 48 px   |
| _mipmap-hdpi_    | 72 × 72 px   |
| _mipmap-xhdpi_   | 96 × 96 px   |
| _mipmap-xxhdpi_  | 144 × 144 px |
| _mipmap-xxxhdpi_ | 192 × 192 px |
