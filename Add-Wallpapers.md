_Frames_ can fetch wallpaper data from a JSON file.

> **New to JSON?**  
> [Read the tutorial](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON) to get started.

## Basics

A parent array houses wallpaper objects, which require two key–value pairs: `name` and `url`. Seven more are accepted.

```json
[
  {
    "name": "First Wallpaper",
    "url": "https://www.example.com/first-wallpaper.png"
  },
  {
    "name": "Second Wallpaper",
    "url": "https://www.example.com/second-wallpaper.png"
  },
  {
    "name": "Third Wallpaper",
    "url": "https://www.example.com/third-wallpaper.png"
  }
]
```

## Property Reference

Wallpaper objects accept nine key–value pairs in total.

| Key                                                                 | Data Type | Definition                | Notes                                          |
| ------------------------------------------------------------------- | --------- | ------------------------- | ---------------------------------------------- |
| `name`                                                              | String    | Wallpaper Name            |                                                |
| `url`                                                               | String    | Wallpaper Image           | Direct URL                                     |
| `author` ![](https://img.shields.io/badge/-Optional-inactive)       | String    | Wallpaper Author          |
| `thumbnail` ![](https://img.shields.io/badge/-Optional-inactive)    | String    | Thumbnail Image           | Direct URL                                     |
| `collections` ![](https://img.shields.io/badge/-Optional-inactive)  | String    | Collections to Include In | Comma-Separated List (`COLLECTION,COLLECTION`) |
| `downloadable` ![](https://img.shields.io/badge/-Optional-inactive) | Boolean   | Allows Downloading        |
| `size` ![](https://img.shields.io/badge/-Optional-inactive)         | Integer   | File Size in Bytes        |
| `dimensions` ![](https://img.shields.io/badge/-Optional-inactive)   | String    | Image Resolution          |
| `copyright` ![](https://img.shields.io/badge/-Optional-inactive)    | String    | Licensing Information     |

## Connect to App

Upload your JSON file online and obtain a direct URL to it. Overwrite the value of `json_url` in _/app/src/main/res/values/dashboard_setup.xml_.

```xml
<string name="json_url">https://jahir.dev/frames/frames.json</string>
```
