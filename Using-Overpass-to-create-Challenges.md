Overpass is a powerful query language for OSM. You can ask it things like "Show me all water fountains in Rome" or "Show me banks that are more than 1km away from a police station". 

You can use Overpass queries directly in MapRoulette to generate tasks when you create a new Challenge. This page is here to help you do this, and avoid common mistakes.

### A simple example

Imagine that you want to create a Challenge to have mappers look at bus stop nodes in a certain area. [This Overpass query](http://overpass-turbo.eu/s/Wh4) will give you all `highway=bus_stop` nodes in Salt Lake City:

```
area[name="Salt Lake City"]->.a;
node[highway=bus_stop](area.a);
out meta;
```

Explaining the full syntax of Overpass QL (the language this query is written in) is outside the scope of this article. Please look at the [language reference](https://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL), [examples](https://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_API_by_Example) and other Overpass related pages on the OSM wiki.

You can plug this query right into MapRoulette when you create a Challenge:

![](https://user-images.githubusercontent.com/120452/87983753-1f76b580-ca96-11ea-89d0-c6373a54031e.png)

After completing the Challenge wizard, your Tasks will reflect the result of the Overpass Query:

![](https://user-images.githubusercontent.com/120452/87983923-606eca00-ca96-11ea-8ba4-c06bdf0ff1df.png)

### Working with Overpass Turbo



### Examples