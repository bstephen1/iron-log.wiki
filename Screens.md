# Session

The session screen is where you log your exercises for the day. The screen is divided into a title area and a record card area. 


### Title area

<img width="320" alt="title area" src="https://github.com/bstephen1/iron-log/assets/17125707/9ec81590-5eec-4fbc-83ea-8d4d24d72d24">

The title area has the following features:
* date selector: switch to a session on a different day. Previous sessions are marked with a badge icon. 
* bodyweight input: view latest [weigh-in](https://github.com/bstephen1/iron-log/wiki#weigh-ins) data. This value is used in any bodyweight exercises. You can also perform a weigh-in by editing the value (or re-confirming the same value if your weight has not changed).
* rest timer: The [rest timer](https://github.com/bstephen1/iron-log/wiki#rest-timer) begins counting when "start rest timer" is clicked.
* kg / lbs converter  


### Record cards

A record card represents a single exercise performed for one or more sets. Records are grouped together as a horizontal slider. A new record can be added by sliding to the rightmost record and selecting an exercise to add. 

![swipe record cards](https://github.com/bstephen1/iron-log/assets/17125707/4e3f1fe6-e5f0-4a72-8b2d-85f0fbaf724c)

Each record will automatically fetch history for previous records that match the same exercise + set type + active modifiers. Clicking on the date will route to that session. 

![fetch history](https://github.com/bstephen1/iron-log/assets/17125707/d9d36014-a81d-41eb-9ab1-385c5092a3d1)


Each record card has the following actions available in the action bar of the card:
* [record notes](https://github.com/bstephen1/iron-log/wiki#notes)
* [exercise notes](https://github.com/bstephen1/iron-log/wiki#notes)
* [change units](https://github.com/bstephen1/iron-log/wiki#units)
* manage exercise: go to the [manage screen](https://github.com/bstephen1/iron-log/wiki/Screens#manage) for the current exercise
* move left / right: swaps the current card one position to the left / right
* delete 

![card actions](https://github.com/bstephen1/iron-log/assets/17125707/8714322b-8eca-47b9-b5ef-8f2e0faba186)


# History


The history screen allows you to query your past session data to retrieve previous records, and display the data in a graph. 


### Query filter

The filter fields determine which records are fetched. 

<img width="320" alt="query filter" src="https://github.com/bstephen1/iron-log/assets/17125707/363c2e40-73c3-4ce3-95f3-aff037c1f7b1">

Modifier and Set type fields have additional filtering options that can be accessed via the hourglass buttons.

<img width="320" alt="modifier options" src="https://github.com/bstephen1/iron-log/assets/17125707/73dd2f6b-cba7-4453-ac9a-87f0a3701a5c">

The date range can be selected as one of several preset ranges directly in the dropdown, such as "last 3 months", or a custom range. 

<img width="320" alt="custom date" src="https://github.com/bstephen1/iron-log/assets/17125707/90391e30-94d1-4c71-9b4e-62790ea6a40d">


### History cards

In addition to the graph, history is displayed in the familiar card form. Like with record cards, clicking the date will route to that session. 

<img width="320" alt="history cards" src="https://github.com/bstephen1/iron-log/assets/17125707/a947948a-612f-4007-ba73-19f95da1d608">

### Graph options

<img width="320" alt="graph options" src="https://github.com/bstephen1/iron-log/assets/17125707/fbb8a2e0-6a08-4073-9d70-cd02240f54e9">

* Show bodyweight: bodyweight history is displayed on the graph along with any other record data. Defaults to on. Shows official weigh-ins only unless "use unofficial weigh-ins" is switched on.
* Use unofficial weigh-ins: include unofficial weigh-ins with bodyweight data. Disabled if "show bodyweight" is off. 
* Use smoothed line: smooths the graph's line 
* clothing offset: only enabled when "use unofficial weigh-ins" is on. Unofficial weights are subtracted by this number to better approximate official weigh-ins. 
* Record display: each point on the graph represents an exercise record, which can have multiple sets. The record display determines how the data from all the sets in a record is condensed into a single value to display as a point on the graph. 

![record display](https://github.com/bstephen1/iron-log/assets/17125707/8959e7ea-621e-4b79-a2e3-e500c1120781)


# Manage

The manage screen allows you to create and edit your bank of exercises, modifiers, and categories. 


### Exercises

<img width="320" alt="manage top" src="https://github.com/bstephen1/iron-log/assets/17125707/d55ac499-edc6-4454-ae28-1b55a235be39">

* name: all exercises must have a unique name
* status: toggle between "active" or "archived" status. Archived exercises will not appear as options for new records in the sessions screen. Existing records using an archived exercise are unchanged.
* equipment weight: (optional) if provided, the exercise will use [split weight](https://github.com/bstephen1/iron-log/wiki#split-weight) if it is not already, and the equipment weight will be added to the total weight.
* categories: an exercise may have one or more categories
* modifiers: manage the set of modifiers for this exercise. This defines which modifiers are possible to select from in exercise records when using this exercise. 

<img width="320" alt="manage bottom" src="https://github.com/bstephen1/iron-log/assets/17125707/76fc1381-055c-4d91-a25b-a2e5f109cafb">

* attributes: control whether this exercise is considered bodyweight / unilateral
* notes: manage exercise notes
* actions: a list of actions available to perform on this exercise

<img width="320" alt="manage usage" src="https://github.com/bstephen1/iron-log/assets/17125707/1a22643a-cfe7-48ba-8f34-8ed50b28b29b">

The usage button shows the 10 most recent usages for this exercise. Each date can be clicked to route directly to that session. If an exercise has any usage, it cannot be deleted.


### Modifiers

Modifiers follow the same pattern as exercises. The only unique field they have is "exercises". 

<img width="320" alt="manage modifier" src="https://github.com/bstephen1/iron-log/assets/17125707/602af773-86fc-4e04-8076-8f8e71516392">

* exercises: manage which exercises the modifier belongs to. Adding an exercise here is equivalent to switching to the exercise tab and adding this modifier to the exercise. A modifier can only be deleted if this field is empty.


### Categories

Categories look the same as modifiers except they don't have a field for equipment weight.

<img width="320" alt="manage category" src="https://github.com/bstephen1/iron-log/assets/17125707/8ed816d3-8f11-4fe1-992f-6d4b356aac0c">

