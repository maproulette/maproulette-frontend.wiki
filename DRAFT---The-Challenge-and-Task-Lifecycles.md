*This document does not describe the current production situation*

This document describes the lifecycles of Challenges and Tasks in MapRoulette from a developer's perspective. It is not written or intended to be useful for Mappers.

# Challenge Lifecycle

A Challenge goes through various lifecycle states. Most states can be set manually by the Challenge owner, and some will be triggered by events.

## `READY`

The Challenge exists, but is not visible to mappers. It will not show up in Search results, the Leaderboard, or any Metrics.

This State does not guarantee that there are mappable Tasks available to the user.

### Triggering Events
* The Challenge is successfully created using the `POST /challenge` API call
* The Challenge is successfully created using the Challenge Wizard
* The Challenge is set to `READY` using the `PUT /challenge/status` API call **Does not currently exist**
* The Challenge is set to `Not Published` in the Challenge Administration screen
* The last remaining Mappable Task becomes Unmappable

## `PUBLISHED`

The Challenge exists and is visible to mappers. It will show up in Search results, the Leaderboard, and Metrics.

When this State is set, the system will check for the existence of Mappable Tasks. If there are none, the State will be set to EXHAUSTED instead. Consequently, when setting this State, you should always check the returned State.

### Triggering Events
* The Challenge is set to `PUBLISHED` using the `PUT /challenge/status` API call **Does not currently exist**
* The Challenge is set to `Published` in the Challenge Administration screen

## `EXHAUSTED`

Functionally similar to READY, this State indicates that a PUBLISHED Challenge has run out of Mappable Tasks. It cannot be set manually.

### Triggering Events
* The last remaining Mappable Task becomes Unmappable

## `DELETED`

The Challenge was deleted by its owner. All associated Tasks are set to `DELETED` as well. This is an irrecoverable state. The Challenge metadata may still be retrieved, but not modified. **Is this in line with REST best practices?**

### Triggering Events
* The Challenge is deleted from the Challenge Administration screen
* The Challenge is deleted using the `DELETE /challenge/{id}` API call.

# Task Lifecycle

A Task goes through various lifecycle states. Most states can be set manually by the Challenge owner, and some will be triggered by events.

## `READY`
The Task exists and is visible to Mappers if the Challenge it belongs to is set to `PUBLISHED`.

A `READY` Task is Mappable.

### Triggering Events
* The Task is successfully created using the [`POST /challenge/{id}/tasks` API call](https://maproulette.org/docs/swagger-ui/index.html?url=/assets/swagger.json#/Challenge/createChildren)
* The Task is successfully created in the Challenge Administration screen
* The Task is set to `READY` using the `PUT /challenge/{id}/task/status` API call **Does not currently exist**

## `SKIPPED`
The Task exists and is visible to Mappers if the Challenge it belongs to is set to `PUBLISHED`. Functionally similar to `READY`.

A `SKIPPED` Task is Mappable.

### Triggering Events
* A Mapper skipped the Task
* The Task is set to `SKIPPED` using the `PUT /challenge/{id}/task/status` API call **Does not currently exist**

## `TOOHARD`
The Task exists and is visible to Mappers if the Challenge it belongs to is set to `PUBLISHED`. Functionally similar to `READY`.

A `TOOHARD` Task is Mappable. However, when a Mapper marks a Task as `Too Hard`, a counter associated with the Task is incremented. When the counter reaches the threshold set by the owner for the amount of times a Task can be marked as `Too Hard`, the task will be set to `UNMAPPABLE`.

### Triggering Events
* A Mapper marked the Task as Too Hard AND the threshold is not reached (see above)
* The Task is set to `TOOHARD` using the `PUT /challenge/{id}/task/status` API call **Does not currently exist**

## `NOISSUE`
The Task exists and is visible to Mappers if the Challenge it belongs to is set to `PUBLISHED`. Functionally similar to `READY`.

A `NOISSUE` Task is Mappable. When a Mapper marks a Task as `Not an Issue`, a counter associated with the Task is incremented. When the counter reaches the threshold set by the owner for the amount of times a Task can be marked as `Not an Issue`, the task will be set to `UNMAPPABLE`.

### Triggering Events
* A Mapper marked the Task as Too Hard AND the threshold is not reached (see above)
* The Task is set to `TOOHARD` using the `PUT /challenge/{id}/task/status` API call **Does not currently exist**

## `FIXED`
The Task exists and is marked as `Fixed` by a Mapper.

### Triggering Events
* A Mapper marked the Task as `Fixed`
* The Task is set to `FIXED` using the `PUT /challenge/{id}/task/status` API call **Does not currently exist**

## `UNMAPPABLE`
The task exists but has been marked as `Too Hard` or `Not an Issue` more times than the Challenge allows. `UNMAPPABLE` Tasks will not be served to Mappers, but can be accessed if the Mapper knows its URL.

### Triggering Events
* A Mapper marked the Task as `Too Hard` or `Not an Issue` AND the Task reached its threshold for the amount of 
* The Task is set to `UNMAPPABLE` using the `PUT /challenge/{id}/task/status` API call **Does not currently exist**

## `DELETED`
The Task was deleted by its owner. This is an irrecoverable state. The Task metadata may still be retrieved, but not modified. **Is this in line with REST best practices?**

### Triggering Events
* The Task is deleted from the Challenge Administration screen
* The Task is deleted using the `DELETE /challenge/{id}/task/{id}` API call
* The Task's parent Challenge was deleted

## A Note on Changing Task State
Using the API, a Task can be set to any State from any other State with the exception of `DELETED` tasks. The onus is on the Challenge owner to ensure that the State transitions make sense. For example, it is unlikely that an `UNMAPPABLE` Task should magically become `READY` again unless there is new evidence (like fresh aerial imagery, new street level images, etc.), the Task instructions are improved, or any reason exists that could lead you to assume that Mappers should take another shot at these Tasks.