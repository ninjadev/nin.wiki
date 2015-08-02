```
{
  "startFrame": 0,
  "endFrame": 100,
  "color": #ff0000,
  "type": "BlankLayer",
  "config": {
    "custom_key": "custom_value"
  },
  "dependencies": [
    "NameOfOtherLayer"
  ]
}
```

## Declaring a dependency

`dependencies` is a list of javascript functions (also filenames).
nin will make sure that a dependency is available before the layer is loaded.
nin will also reload your layer automatically when a dependency is updated.
Make sure that the dependencies you declare exist both as a function, and is also the name of the javascript file containing the function (or else Bad Things™ will happen).