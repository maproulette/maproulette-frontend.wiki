MapRoulette will look for certain special fields and properties on your task feature to assign the task a unique external identifier. It's common to use an OSM id for this purpose for features that have one. Among other things, using an OSM id allows MapRoulette to pass the id to editors like iD and JOSM so that they can preselect the feature during editing.

> Note: there is currently an [open issue](https://github.com/osmlab/maproulette3/issues/952) to rethink how this process of external identification occurs, so it is likely to vary in future from what is documented below

At present, MapRoulette looks for external identifiers first on the feature fields and then within the feature's properties. It stops as soon as it finds a matching field or property. It looks for the following, in this order:
```
id
@id
osmid
name
```

If none of those are found on either the feature fields or its properties, then a [random UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier#Version_4_(random)) is generated and assigned as an external identifier.

> Note: MapRoulette will always inspect external identifiers to determine if they match the format of OSM ids before treating them as such, so a UUID will not get treated as an OSM id.