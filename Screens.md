# Session

The session screen is where you log your exercises for the day. The screen is divided into a title area and a record card area. 


### Title area

![Title area](https://github.com/bstephen1/iron-log/assets/17125707/9ec81590-5eec-4fbc-83ea-8d4d24d72d24)

The title area has the following features:
* date selector: switch to a session on a different day. Previous sessions are marked with a badge icon. 
* bodyweight input: view latest weigh-in data. This value is used in any bodyweight exercises. You can also perform a weigh-in by editing the value (or re-confirming the same value if your weight has not changed).
* rest timer: The rest timer begins counting as soon as "start rest timer" is clicked, and has the following features:
  * pause 
  * reset: resets stopwatch
  * stop: resets rest timer to initial state
  * finish: stops timer and shows total session time (sum of all rest times combined)
* kg / lbs converter  


### Record cards

(todo gif scrolling)

A record card represents a single exercise performed for one or more sets. Each record will automatically fetch history for previous records that match the same exercise + set type + active modifiers. Records are grouped together as a horizontal slider. A new record can be added by sliding to the rightmost record and selecting an exercise to add. 

Each record card has the following actions available in the action bar of the card: 
* record notes
* exercise notes
* change units
* manage exercise: go to the manage screen for the current exercise
* move left / right: swaps the current card one position to the left / right
* delete 


# History

The history screen allows you to query your past session data to retrieve previous records, and display the data in a graph. 


### Query filter

The filter fields determine which records are fetched. 

![Query filter](https://github.com/bstephen1/iron-log/assets/17125707/363c2e40-73c3-4ce3-95f3-aff037c1f7b1)

Modifier and Set type fields have additional filtering options that can be accessed via the hourglass buttons.

![Modifier options](https://github.com/bstephen1/iron-log/assets/17125707/73dd2f6b-cba7-4453-ac9a-87f0a3701a5c)


### Graph options

![Graph options](https://github.com/bstephen1/iron-log/assets/17125707/fbb8a2e0-6a08-4073-9d70-cd02240f54e9)

* Show bodyweight: bodyweight history is displayed on the graph along with any other record data. Defaults to on. Shows official weigh-ins only unless "use unofficial weigh-ins" is switched on.
* Use unofficial weigh-ins: include unofficial weigh-ins with bodyweight data. Disabled if "show bodyweight" is off. 
* Use smoothed line: smooths the graph's line 
* clothing offset: only enabled when "use unofficial weigh-ins" is on. Unofficial weights are subtracted by this number to better approximate official weigh-ins. 
* Record display: determine how the data from all the sets in a record is condensed into a single value to display as a point on the graph. 

(todo gif)


# Manage

The manage screen allows you to create and edit your bank of exercises, modifiers, and categories. 

(todo gif switching tabs)

Exercises can be toggled between an "active" or "archived" status. Archived exercises will not appear as options for new records in the sessions screen. Existing records using an archived exercise are unchanged. 