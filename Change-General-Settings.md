_app/src/main/res/values/dashboard_setup.xml_ contains general settings.

## Top App Bar Image

You can replace the Top App Bar title with an image. Create a drawable in _app/src/main/drawable_ and enter its name (no file extension) inside `toolbar_logo`.

```xml
<string name="toolbar_logo"></string>
```

## Interface Animations

`animations_enabled_by_default` controls if UI animations are turned on by default.

- `true` enables animations by default. ![](https://img.shields.io/badge/-Default-informational)
- `false` requires opt-in via Settings.

```xml
<bool name="animations_enabled_by_default">true | false</bool>
```

## Version Info in Settings

`show_versions_in_settings` shows or hides version info from Settings.

- `true` shows dashboard and app versions in Settings. ![](https://img.shields.io/badge/-Default-informational)
- `false` hides version information from Settings.

```xml
<bool name="show_versions_in_settings">true | false</bool>
```

## Default Appearance

You can set a default appearance for new installations via `default_theme`.

- `0` sets light appearance as default.
- `1` sets dark appearance as default. ![](https://img.shields.io/badge/-Default-informational)
- `2` mirrors system appearance.

```xml
<integer name="default_theme">1 | 2 | 3</integer>
```

## Dark Mode Variant

`amoled_theme_enabled_by_default` defines whether to use pitch black by default.

- `true` uses pitch black backgrounds.
- `false` uses dark grey backgrounds. ![](https://img.shields.io/badge/-Default-informational)

```xml
<bool name="amoled_theme_enabled_by_default">true | false</bool>
```
