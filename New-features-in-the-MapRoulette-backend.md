The new MapRoulette web site uses the same backend as the previous version, but we implemented a number of enhancements to support the new version's functionality. Below are some highlights.

If you are interested in contributing to the backend code, head over to [the separate Github repository](https://github.com/maproulette/maproulette2). Note that this is the repository for the previous version of MapRoulette, because backend and web site used to be a monolithic application. The new version separates frontend and backend code into separate applications. Over time, we will probably remove the frontend code from the `maproulette2` repository and rename it to something more appropriate.

## Virtual Challenges
The concept of a Challenge has been expanded to include the idea of a Virtual Challenge. A Virtual Challenge is simply a collection of tasks from one or more Challenges bound by a some bounding box and optionally some filtering parameters. So if you want to work with any tasks in your local city, you can create a Virtual Challenge that encompasses all the tasks within the bounds of your city. 

## OSM Changeset Matcher
The one disconnect in MapRoulette has always been fixing of a task and the actual fix submitted to OSM. In the background we will attempt to match a specific fix based on the geometry bounding box of the task and the time that the task was fixed. There are various reasons why we will not be successful in finding the correct OSM changeset, so it is restrictive, but in initial tests we were able to match roughly 70% of changesets matching to a task. These feature is currently not displayed in the Beta UI, however we are attempting to find changesets in the background and feature could be included in a final release.

## Delayed Deletion
The deletion of large challenges always took long due to the number of tasks within the challenge, this feature will allow for the projects and challenges to be flagged for deletion and then only later deleted by the server. This allows immediate removal from the searchable areas of the website but also allows the user to "undelete" the Project or Challenge if this was done accidentally. 

## Miscellaneous
Other features and bug fixes can be found in the release notes for the V3 releases in the [maproulette2](https://github.com/maproulette/maproulette2/releases) project.