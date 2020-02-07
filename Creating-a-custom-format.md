Style Dictionary provides a number of [built-in formats](https://github.com/indiana-university/rivet-source/wiki/Using-Style-Dictionary's-built-in-formats) for manipulating tokens; however, a token can be manipulated using custom formats. To accomplish this, Style Dictionary provides the `registerFormat` method. The following example takes the dictionary (created by [Style Dictionary](https://amzn.github.io/style-dictionary/#/) from the source tokens) and produces a [Sass map](https://github.com/indiana-university/rivet-source/wiki/Create-a-sass-map-from-a-design-token) called `rvt/scss/map-simple`:

**gulpfile.js**:
```
StyleDictionary.registerFormat({
  name: 'rvt/scss/map-simple',
  formatter: function(dictionary) {
    const allProperties = dictionary.allProperties;
    let output = '';
    output += `$${this.mapName || 'tokens'}: (\n`;
    output += allProperties
      .map(function(prop) {
        let line = '';
        if (prop.comment) {
          line += `  // ${prop.comment}\n`;
        }
        line += `  '${prop.attributes.type}-${prop.attributes.item}': ${prop.value}`;
        return line;
      })
      .join(`,\n`);
    output += `\n);\n`;
    return output;
  }
})
```

This newly-registered format is then called within the configuration on a specific platform (and filter, if needed:

**.tokens.config.js**
```
  "source": [
    "src/tokens/**/*.json"
  ],
  "platforms": {
    "src/sass/core": {
      transformGroup: 'scss',
      buildPath: 'src/sass/core/',
      files: {
        destination: 'maps/breakpoints.scss',
        filter: 'isBreakpoint',
        format: 'rvt/scss/map-simple',
        mapName: 'breakpoints'
      }
    }
```