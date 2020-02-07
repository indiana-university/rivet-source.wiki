While all of the design tokens are formatted together into one destination file by default, they can also be configured to be filtered before moving on to the formatting. This is accomplished by using the `registerFilter` method:

**gulpfile.js**:

```
StyleDictionary.registerFilter(
  {
    name: 'isBreakpoint',
    matcher: function(prop) {
      return prop.attributes.category === 'breakpoint';
    }
  }
);
```

The previously registered filter `isBreakpoint` will be used filter out the tokens within the category `breakpoint`. Filters are used with formats to filter specific tokens toward a desired formatting rule.

**.tokens.config.json**:

```
{
  "source": [
    "src/tokens/**/*.json"
  ],
  "platforms": {
    "src/sass/core": {
      transformGroup: 'scss',
      buildPath: 'tokens/scss/',
      files: {
        destination: 'maps/breakpoints.scss',
        filter: 'isBreakpoint',
        format: 'scss/map-flat',
        mapName: 'breakpoints'
      },
    }
  }
}
```
