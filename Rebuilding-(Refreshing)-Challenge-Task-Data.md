> This page describes upcoming features for version 3.1.1 that may not yet be available

As a challenge owner, you may wish to occasionally rebuild the tasks in your challenge with more recent data to add new tasks, update existing ones, and clear out untouched stale ones that no longer need to be addressed.

In order for your challenge to be rebuildable, each task feature must contain a supported id property with a unique id (within the challenge) so that existing tasks can be matched up with updated feature data. Challenge tasks generated from Overpass queries automatically contain ids (including exported GeoJSON files from Overpass Turbo), so nothing more is required. But for challenges with tasks generated from local or remote GeoJSON, you will need to ensure these ids are included if you wish your challenge to be rebuildable.

As of this writing, supported id property names are: `id`, `@id`, `osmid`, and `name` (they will be checked in that order).

For example, the following feature representing a museum contains an id property named `@id`:

```
 {
   "type": "Feature",
   "properties": {
     "@id": "relation/1553447",
     "addr:city": "Detroit",
     "addr:housenumber": "5200",
     "addr:postcode": "48202",
     "addr:street": "Woodward Avenue",
     "building": "yes",
     "name": "Detroit Institute of Arts",
     "opening_hours": "Tu-Th 09:00-16:00, Fr 09:00-22:00, Sa,Su 10:00-17:00",
     "tourism": "museum",
     "type": "multipolygon",
     "website": "http://www.dia.org/",
     "wikidata": "Q1201549",
     "wikipedia": "en:Detroit Institute of Arts"
   }
```

It's important that the same features in your original GeoJSON file and updated GeoJSON file use the same ids so they can be matched up, or you may end up with duplicated tasks. For example, if an updated GeoJSON file contained new opening hours for the museum above, the feature in the updated GeoJSON file should contain a supported id property with the value of `relation/1553447` so that it will be successfully matched with the existing task for the museum.