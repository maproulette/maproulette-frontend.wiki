MapRoulette 3 is the third major release of MapRoulette. On this page, we will highlight the most important new features. Even if you have never used MapRoulette before, you will find this page useful to get familiar with the interface. MapRoulette keeps the same backend from MapRoulette 2 but creates a brand new interface. This means that no migration of challenges are required and while MapRoulette 3 is still in beta anything you create in MapRoulette 2 will also be available in MapRoulette 3.

## Search
Better ways to discover Challenges you are interested in has been the single most requested improvement. We have spent a lot of time thinking about this, and listening to your feedback. We think you will really enjoy the new ways MapRoulette offers to discover interesting Challenges for you to work on.

![](https://user-images.githubusercontent.com/120452/37780645-265e7324-2dbd-11e8-9cae-d785f029def2.png)

### Categories
Challenge authors can now assign a category to their Challenge, such as Roads, Buildings or Land Use. You can use these categories to quickly narrow down what is interesting to you.

### Location
MapRoulette 3 features much improved location based filtering. You can limit your Challenge search to the current map view as you zoom and pan around. 

### Free text
You can use the free text search field to narrow down the list of Challlenges to match any text you enter. MapRoulette will seach Challenge titles and descriptions (FIXME is this true?) for you.

### Challenge List
A list of Challenges that match your filter results is now always visible on the left side of the MapRoulette window. It will update in real time as you select filters from the drop down menus, use the free text field, and pan and zoom the map.

![](https://user-images.githubusercontent.com/120452/37780904-b2c2e64c-2dbd-11e8-8305-1e694051359e.gif)

## Map Display
MapRoulette will now show you where the Tasks in a Challenge are located when you click on a Challenge in the list. As the Task information loads, MapRoulette will first display a bounding box to give you a rough idea. When the Task locations are loaded, you will see them on the map. If there are many, they will be clustered. Zooming in will then show you individual Tasks. You can click on a Task to work on it.

![](https://user-images.githubusercontent.com/120452/37781738-4bb2eea0-2dbf-11e8-837e-2c5aa09965f0.gif)

## Working on Tasks
MapRoulette now gives you more freedom to decide how you want to work in MapRoulette. 

### Random or Nearby
The name *MapRoulette* suggests an element of chance. Tasks within a Challenge used to be served completely at random. This meant that you jump around the map as you work on Tasks. Not everyone appreciated this. We received a lot of requests to offer a way to work on Tasks in a specific area. MapRoulette now offers this. After starting a Task, you can decide if you want your next Task to be one nearby or a random one from the same Challenge. MapRoulette will remember your choice.

To change this setting, look for the Random / Nearby switch in below the Task instruction.

### Tracking Tasks
MapRoulette now lets you track a Task. This is useful if you want an easy way to come back to a Task later. When you track a Task, it will be added to the list of tracked Tasks in your Profile page.

To track a Task, click the *Track* switch above the Task instruction.

### Saving Challenges

If you like a particular Challenge, MapRoulette now offers an easy way to save it. When you return to MapRoulette, your saved Challenges will always appear at the top of the list.

To save a challenge, click on the title to reveal the details, and then click 'Save'. You can 'Unsave' in the same way. 

<img src="https://user-images.githubusercontent.com/120452/37784115-131cba20-2dc5-11e8-80a3-9033f6ea61c2.png" height=300>

## Working Together

### Commenting

MapRoulette lets you comment on individual Tasks. You can use this feature to let other mappers know why you skipped a Task or marked it as Too Hard, for example. The Challenge author will also be able to review comments, perhaps to make improvements to the Challenge. So you can use comments to let the author know your feedback as well.

When you comment on a Task, it will be tracked for you automatically. FIXME is that true?

To comment on a Task or review previous comments, look for the comment field below the Task instruction.

### Virtual Challenges

**This feature is not yet enabled on maproulette.org. The final user interface may look different from what is pictured here.**

A new concept in MapRoulette is the Virtual Challenge. This is still very much a work in progress and something we would really like your feedback on. A Virtual Challenge is an impromptu Challenge you can create yourself out of the available Tasks for the area you are interested in. This lets you systematically solve all MapRoulette tasks, regardless of the Challenge, in your area. This can be fun and useful for a Mapping Party!

To create a Virtual Challenge, go to the main Challenge list view by clicking on *Challenges* in the top menu. Next, use the map to zoom in to the area you are interested in. When zoomed in far enough, you will see that individual tasks are loaded and displayed on the map. You will also notice that a button 'Work on mapped Tasks' appears at the top of the Challenges list. By clicking this button, you create a Virtual Challenge that consists of all the currently visible Tasks. If you want, you can use the filters to narrow down the Tasks further before you create your Virtual Challenge. FIXME true?

![](https://user-images.githubusercontent.com/120452/37783936-adfe2368-2dc4-11e8-8034-de5a5152995c.gif)

## News for Challenge Authors

We made some of the most significant improvements in this new version of MapRoulette in the Challenge creation and administration sections. We hope the improvements make Challenge creation easier and less error prone. A greatly enhanced metrics and activity view lets you keep close tabs on the progress mappers are making solving the Tasks in your Challenge.

## Challenge Wizard

If you have created a MapRoulette Challenge before, you will recognize the step by step wizard 

### Project-level metrics

As with the previous version, a Project is created for you when you first sign in to MapRoulette. Your Project contains all your Challenges. MapRoulette now offers Project-level metrics, to give you an at-a-glance overview of how all your Challenges combined are doing.

## New Backend Features
### Virtual Challenges
The concept of a Challenge has been expanded to include the idea of a Virtual Challenge. A Virtual Challenge is simply a collection of tasks from one or more Challenges bound by a some bounding box and optionally some filtering parameters. So if you want to work with any tasks in your local city, you can create a Virtual Challenge that encompasses all the tasks within the bounds of your city. 

### OSM Changeset Matcher
The one disconnect in MapRoulette has always been fixing of a task and the actual fix submitted to OSM. In the background we will attempt to match a specific fix based on the geometry bounding box of the task and the time that the task was fixed. There are various reasons why we will not be successful in finding the correct OSM changeset, so it is restrictive, but in initial tests we were able to match roughly 70% of changesets matching to a task. These feature is currently not displayed in the Beta UI, however we are attempting to find changesets in the background and feature could be included in a final release.

### Delayed Deletion
The deletion of large challenges always took long due to the number of tasks within the challenge, this feature will allow for the projects and challenges to be flagged for deletion and then only later deleted by the server. This allows immediate removal from the searchable areas of the website but also allows the user to "undelete" the Project or Challenge if this was done accidentally. 

### Miscellaneous
Other features and bug fixes can be found in the release notes for the V3 releases in the [maproulette2](https://github.com/maproulette/maproulette2/releases) project.