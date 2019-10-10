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
* The Challenge is set to `READY` using the `PUT /challenge/status` API call
* The Challenge is set to `Not Published` in the Challenge Administration screen
* The last remaining Mappable Task becomes Unmappable

## `PUBLISHED`

The Challenge exists and is visible to mappers. It will show up in Search results, the Leaderboard, and Metrics.

When this State is set, the system will check for the existence of Mappable Tasks. If there are none, the State will be set to EXHAUSTED instead. Consequently, when setting this State, you should always check the returned State.

### Triggering Events
* The Challenge is set to `PUBLISHED` using the `PUT /challenge/status` API call
* The Challenge is set to `Published` in the Challenge Administration screen

## `EXHAUSTED`

Functionally similar to READY, this State indicates that a PUBLISHED Challenge has run out of Mappable Tasks. It cannot be set manually.

### Triggering Events
* The last remaining Mappable Task becomes Unmappable

## `DELETED`

The Challenge was deleted by its owner. All associated Tasks are set to `DELETED` as well. This is an irrecoverable state.

### Triggering Events
* The Challenge is deleted from the Challenge Administration screen
* The Challenge is deleted using the `DELETE /challenge/{id}` API call.

# Task Lifecycle

A Task goes through various lifecycle states. Most states can be set manually by the Challenge owner, and some will be triggered by events.

## READY

## 