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

| Key                                                                 | Required | Data Type | Definition                | Notes                |
| ------------------------------------------------------------------- | -------- | --------- | ------------------------- | -------------------- |
| `name`                                                              | Yes | String    | Wallpaper Name            |                      |
| `url`                                                               | Yes | String    | Wallpaper Image           | Direct/raw URL           |
| `author`       | No | String    | Wallpaper Author          |
| `thumbnail`   | No | String    | Thumbnail Image           | Direct/raw URL           |
| `collections` | No | String    | Collections to Include In | Comma-Separated List |
| `downloadable` | No | Boolean   | Allows Downloading        |
| `size`        | No | Integer   | File Size in Bytes        |
| `dimensions`   | No | String    | Image Resolution          |
| `copyright`  | No | String    | Licensing Information     |

### Wallpapers images from Assets

If you would like to store your wallpapers in your app instead of the cloud, you can do so by putting your files in the `app/src/main/assets` folder, and setting the url to the following format: `file:///android_asset/{file}` ... where `{file}` would be the path to the file under the assets folder.

Example:
| File | URL (in JSON file) |
| ------- | ------- |
| `app/src/main/assets/wallpaper.jpg` | `file:///android_asset/wallpaper.jpg` |
| `app/src/main/assets/folder/0.jpg` | `file:///android_asset/folder/0.jpg` |
  
> Avoid using spaces or special characters for the files names.

## Connect to App

Upload your JSON file online and obtain a direct URL to it. Overwrite the value of `json_url` in _/app/src/main/res/values/frames_setup.xml_.

```xml
<string name="json_url">https://jahir.dev/frames/frames.json</string>
```

If you would like your app to work without requiring internet, you can also store the json file in the assets folder, similar to images.

Simply update the `json_url` to `file:///android_asset/{file}.json`

```xml
<string name="json_url">file:///android_asset/wallpapers.json</string>
```