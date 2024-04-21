## About

Iron Log is a robust training log app that allows you to create a personalized workout plan tailored to your unique goals. Iron Log is designed to be flexible enough to be able to replace a paper journal, with all the added enhancements of technology to track progress over time.

## Features

### Sets

Most training apps are focused entirely on the common weight lifting pattern of sets x reps at a given weight. Iron Log provides additional fields that can be used to expand how sets can be used, allowing you to log and track any fitness related action in a way that makes the most sense to you. By logging your bodyweight over time, you can also track how your performance shifts as your bodyweight changes. 

Sets can use any combination of the following fields: 
* weight
* distance
* time 
* reps
* effort (how hard the set felt)

The field system allows you to easily log sets for nonstandard exercises. Fields are saved per-exercise -- so you only have to set them up once. 

![setFields](https://github.com/bstephen1/iron-log/assets/17125707/28dc518b-c4d5-47ad-82c1-f0422a765dd2)

### Set types

Each exercise record in a session can be assigned a set type representing the goal of each set, allowing you to track your history of that exercise with that same type. 

Set types are built using the form "operator + value + field", and are designed to be readable in natural language as-is. Eg, "exactly 5 reps", "between 8 and 12 reps", "at least 20 minutes". 

The operator connects the value to the selected set field, and can be one of: 
* exactly -- each set equals the value
* at most -- each set is at most the value
* at least -- each set is at least the value
* between -- changes the value to a min and a max. Each set is intended to be within this range.
* total -- the value represents a target value over all sets which they should add up to collectively. 
* rest -- can only be used with "time" field. The value represents rest time between sets. 

![setTypes](https://github.com/bstephen1/iron-log/assets/17125707/9c1c0913-4e7e-49ef-a7e3-36a365a01e02)

### Modifiers

Exercises can be fine tuned further with modifiers. A modifier allows you to keep track of tweaks to an exercise that change it enough to be notable for tracking history. By default, history is only fetched for records using the same exercise with the same active modifiers. 

![modifier](https://github.com/bstephen1/iron-log/assets/17125707/2142a103-bca4-400d-b48d-362077765cb9)

### History

History is automatically displayed for each record. The history will match records with the same exercise name, set type, and modifiers. For more detailed history searches and graphs there is a dedicated [history page](https://github.com/bstephen1/iron-log/wiki/Screens#history).

### Categories

Exercises can be assigned to one or more user-defined categories to aid in grouping them, such as "hamstrings" or "squat variation". 

![categoryFilter](https://github.com/bstephen1/iron-log/assets/17125707/d36d2b4a-a41c-4551-bd9a-d916367b3b7d)

### Notes

Notes can be stored on a record or an exercise. 

Exercise notes will be visible any time that exercise is used. Each note can be given modifier tags to signify if it applies only to certain modifiers. 

(todo gif of exercise notes)

Record notes are visible for a specific record, and can optionally be given a tag to specify a specific set the note applies to. Notes can also be given the "session" tag to propagate the note to all records in the session. 

(todo gif of record notes)

### Special attributes

Iron Log supports the following attributes which can be toggled for any exercise: 
* Bodyweight: a bodyweight exercise involves work done involving your own bodyweight (eg, pullups). This attribute allows you to track plate weight (added weight) and total weight (plate weight + bodyweight). 

(todo gif showing set header plate/total weight label)

* Unilateral: exercises that are only done one side at a time, so it may be that one side is weaker than the other. This attribute allows you to easily specify a side (left/right/both) when performing a set. 

(todo gif unilateral)

### Weigh-ins

Weigh-ins can be classified as either official or unofficial.
* Official: used to track bodyweight accurately. Typically these weigh-ins are performed at the same time of day under similar conditions, to minimize day to day variability.
* Unofficial: can be used to measure weight at the gym when performing a bodyweight exercise, to get a more accurate measure of the exact bodyweight at the time the exercise was done. 

(todo gif)

### Equipment weight

Exercises can be assigned a weight that is automatically added to the total weight. Modifiers can also be assigned a weight that will be added if the modifier is used. 

(todo gif adding modifier)

### Units

Units can be stored per-exercise to override global defaults.

(todo gif changing units)

### Rest timer

The rest timer can track time between sets. When the session is marked as finished it displays the total session time. 

(todo gif)