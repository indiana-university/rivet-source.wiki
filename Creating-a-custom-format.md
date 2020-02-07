If you would like to adjust a format's output, this can be accomplished by creating a new format using the method `registerFormat`. The following example takes the dictionary (created by Style Dictionary from the source tokens) and creates a Sass map structure output called `rvt/scss/map-simple`:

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