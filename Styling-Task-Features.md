MapRoulette supports a subsetof the [simplestyle](https://github.com/mapbox/simplestyle-spec/blob/master/1.1.0/README.md) specification for customizing the appearance of polygon, polyline, or multigeometry features within a Task. **Styling of points/nodes is not currently supported.**

The following simplestyle properties can be used:

| Property         | Description                                           |
|:-----------------|:------------------------------------------------------|
| stroke           | Outline color                                         |
| stroke-width     | Thickness of outline                                  |
| stroke-opacity   | Translucency of outline                               |
| fill             | Fill color (inside the outline)                       |
| fill-opacity     | Translucency of the fill                              |

Some notes and caveats:
* colors need to be expressed as [web hex colors](https://en.wikipedia.org/wiki/Web_colors)
* opacities need to be decimal numbers between 0.0 (transparent) and 1.0 (opaque)
* fill colors can obscure OSM labels, so be careful about high fill-opacity values
* use of colors used by OSM or MapRoulette to convey special meaning could confuse your mappers

### Example

The following set of properties results in a Way being rendered with a purple stroke (outline) and 50%-opaque fuschia fill, as shown below:

```json
"properties": {
  "@id": "way/258145134",
  "amenity": "community_centre",
  "building": "yes",
  "stroke": "#800080",
  "fill": "#FF00FF",
  "fill-opacity": "0.5"
}
```


[[images/simplestyled_way.png | width = 500px ]]