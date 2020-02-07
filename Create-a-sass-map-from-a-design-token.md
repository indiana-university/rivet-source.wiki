Once you have [created a design token](https://github.com/indiana-university/rivet-source/wiki/Create-a-new-design-token), you can use it to output other formats, such as a sass map. Before you move forward, you will probably need to create a new filter (and possibly a new format) for your map.

## Relevant file structures
```
|-- src
    |-- sass
        |-- core
            |-- maps
                |-- _index.scss
|-- tokens/
    |-- config/
```

## Create new reference for your new map

1. Open the `sass.js` file within `tokens/config/`.
1. Create new object within the `module.exports` array.
1. Add references for destination (should be within `src/sass/core/maps`), filter, format, and mapName.

## Forward new map to Rivet sass

Upon running `npm run start` or `npm run build`, your new map should appear within the `src/sass/core/maps` folder. At this point, the rest of the Rivet sass still doesn't have access to your map. To do so, you need to forward it.

1. Open the `_index.scss` file within `src/sass/core/maps`.
1. Add `@forward 'map-name;` where map-name is the name of your new sass map file.

Your new map will now be available for use within any of the Rivet component sass files.