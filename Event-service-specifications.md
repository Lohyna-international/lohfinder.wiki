## Description 

This service is responsible for storing and accessing events data. It has two main roles : navigating user through all events, give him ability to filter them, sort, find whatever keyword he need; and working with single event : creating it, modifying, etc
Also information about categories (or tags) will be stored here, as well as methods for creating tag or pinning event to specific tag

## Architecture

![image](https://user-images.githubusercontent.com/37078272/142634967-dd76f2de-4b73-458b-bc10-6218a97ec978.png)

In architecture we will follow SOLID principles, meaning dividing our module into independent parts. Each will have it's own field of responsibility, providing some API for other blocks and modules
## API
* CreateEvent(organizer, date, title, etc) returns id

* ModifyEvent(id, what, new_value) returns status

* DeleteEvent(id) returns status

* GetEvent(id) returns Event

* ListEvents(sortKey) returns Events

* ListEventsByTag(tags, sortKey) returns Events

* ListEventsByOrganizer(organizer) returns Events

* CreateCategory(name) returns status

* DeleteCategory(name) returns status

* MergeCategories(listCategories) returns status

## Use cases

### For personal user : 

* List all events future events

* List all events future events near user’s location

* List all events of organizer

* List past events of user

* Getting event info

* List all events in certain category

### For organizer : 

* Creating an event

* Modifying his event

* Deleting his event

* Getting his event info

### For admin : 

* Deleting event

* Modifying event

* Deleting all events of certain category

* Creating category 

* Merging categories

**Created by Nikita Zhavoronkov**

**Last updated: Oct 26, 2021 by Oleg Andrus1 min read**