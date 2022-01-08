(v1.9.0+)

Instead of using numerous command line options for construction complex dialogs, you can use the `--jsonfile` option to define parameters. 

The JSON format uses the same options as specified on the command line with a few exceptions and considerations.

**Note: Command line options can be used in conjunction with a JSON file but any options defined in the file will take precedence.**

Example:

```json
{
  "title" : "An Important Message",
  "titlefont" : "colour=red",
  "icon" : "/Applications/Remote Desktop.app",
  "hideicon" : 1,
  "infobutton" : 1,
  "quitoninfo" : 1,
  "image" : "/Users/Shared/Pictures/Image 1.jpg",
  "imagecaption" : "Test image 1"
}
```

## Differences from command line options

Options that can be used multiple times can be entered in as an array.

For example to specify multiple images and image captions, use a `image` array with `imagename, caption`

```json
{
  "image" : [
    {"imagename" : "/Users/Shared/Pictures/Image 1.jpg", "caption" : "Test image 1"},
    {"imagename" : "/Users/Shared/Pictures/Image 2.jpg", "caption" : "Test image 2"},
    {"imagename" : "/Users/Shared/Pictures/Image 3.jpg", "caption" : "Test image 3"}
  ]
}
```

For multiple `textfield` options, specify a single textfield with the names of the fields as an array

```json
{
  "textfield" : ["Text Entry 1", "Text Entry 2", "Text Entry 3"]
}
```

### Strings and boolean values

Most options will be passed through as string values requiring quotes for the specified values. Some values can be specified as a boolean value though (0 or 1, without quotes). Options that take a boolean value are:

```json
{
  "button2" : 0
  "infobutton" : 0
  "hideicon" : 0
  "moveable" : 0
  "ontop" : 0
  "small" : 0
  "big" : 0
  "fullscreen" : 0
  "json" : 0
  "ignorednd" : 0
  "hidetimerbar" : 0
  "quitoninfo" : 0
}
```