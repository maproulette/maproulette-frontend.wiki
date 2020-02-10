Currently we have two types of Challenges.

1. _Classic_ Challenges where we ask mappers to use the traditional OSM editing software (JOSM, iD) to fix map issues.
2. _Quick Fix_ Challenges, where we ask mapper to make a **decision** about applying tag changes based on what the evidence presented within MapRoulette.

Current thinking about future developments impacts how we classify Challenges. This document aims to provide some direction.

## tl;dr 

Here's a proposed classification of Challenges:

1. **Classic** - Task requires editing outside of MapRoulette
2. **Quick Fix Binary** - Task requires a yes / no decision in MapRoulette, OSM updated directly
3. **Quick Fix Multiple** - Task requires a choice between presented alternatives in MapRoulette, OSM updated directly. 

Each of these have one of three spatial scopes:

1. Global - Tasks span the entire world
2. Regional - Task span a country, province, state, county, city
3. Local - Tasks span a county or city and require local knowledge to resolve

## Quick Fix challenges

Right now we only support the simple use case of 'is the proposed tag change correct yes / no'. A 'yes' effects the proposed tag update using the OSM API.

This concept can be expanded in a variety of ways, outlined below

### Binary Quick Fixes, geometry

The Binary Quick Fix Challenge can be applied to geometries as well, in the following ways.

1. Manually importing atomic geometries, for example building footprints, bus stops, named mountain peaks...
2. Disambiguation, comparing two geometries / POI that are suspected to be the same, proposing to remove one of the two or merging them together, whichever is appropriate.

### Multiple Choice Quick Fixes

The mapper is offered a limited number of alternatives to choose between. This could be either through a drop-down element or a side-by-side presentation, to be determined. Use cases include:

1. Bike infrastructure on a road segment, choose between none, lanes, separate lanes.
2. Type of road intersection

## Local Knowledge challenges

MapRoulette has always been an 'armchair mapping' project. Things will not stay that way. We are preparing the UX to support mobile browsers. Existing mobile OSM mapping tools like Vespucci and GoMap!! either already support loading MapRoulette tasks or support is being worked on. This opens up opportunities for 'Local First' Challenges that uniquely require eyes on the ground, local knowledge. 
