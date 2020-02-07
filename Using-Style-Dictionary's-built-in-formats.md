[Style Dictionary](https://amzn.github.io/style-dictionary/#/) uses _formats_ to define the output of your created files. It comes with many pre-defined formats (such as outputting to CSS variables, Sass variables, Sass maps, or ES6 modules, and others). These can be assigned using the `format` property in the configuration file.

This example is outputting the tokens as Sass variables:

**.tokens.config.js**
```
{
  "source": ["src/tokens/**/*.json"],
  "platforms": {
    "sass": {
      "buildPath": "tokens/scss",
      "transformGroup": "scss",
      "files": [
        {
          "format": "scss/variables",
          "destination": "variables.scss",
          "options": {
            "showFileHeader": false
          }
        }
      ]
    }
  }
}
```

Some built-in formats, such as `scss/map-flat` and `scss/map-deep` have additional options that can be configured. In this example, `mapName` will set the name of the map created in `map.scss` to `$my-tokens`.

**.tokens.config.js**
```
{
  "source": ["src/tokens/**/*.json"],
  "platforms": {
    "sass": {
      "buildPath": "tokens/scss/map",
      "transformGroup": "scss",
      "files": [
        {
          "format": "scss/map-flat",
          "destination": "map.scss",
          "mapName": "my-tokens"
          "options": {
            "showFileHeader": false
          }
        }
      ]
    }
  }
}
```

See the example output below:

**map.scss**
```
$my-tokens: (
  'key1': 'value1',
  'key2': 'value2',
  'key3': 'value'3'
);