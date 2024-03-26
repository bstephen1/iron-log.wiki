# Session

The session screen is where you log your exercises for the day. The screen is divided into a title area and a record card area. 

### Title 

(image)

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

(image)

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

The filter fields determine which records are fetched. Modifier and Set type fields have additional filtering options that can be accessed via the hourglass buttons.

(gif / image of filter)

### Graph options

* Show bodyweight: bodyweight history is displayed on the graph along with any other record data. Defaults to on. Defaults to showing official weigh-ins only.
* Use unofficial weigh-ins: include unofficial weigh-ins with bodyweight data. Disabled if "show bodyweight" is off. 
* Use smoothed line: smooths the graph's line 
* clothing offset: only enabled when "use unofficial weigh-ins" is on. Unofficial weights are subtracted by this number to better approximate official weigh-ins. 
* Record display: determine how the data from all the sets in a record is condensed into a single value to display as a point on the graph. 
(image)


# Manage

The manage screen allows you to create and edit your bank of exercises, modifiers, and categories. 

(gif switching tabs)

Exercises can be toggled between an "active" or "archived" status. Archived exercises will not appear as options for new records in the sessions screen. Existing records using an archived exercise are unchanged. 