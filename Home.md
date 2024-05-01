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

Set types are built using the form "operator + value + field", and are designed to be readable in natural language as-is. Eg, "exactly 5 reps", "between 8 and 12 reps", "at least 20 minutes". Set types are not hard limits, but rather a designator for what the goal of the set is. If your set type is "exactly 5 reps" but you fail the last rep, you can just enter 4 reps for the set instead.

The operator can be one of: 
* exactly -- each set equals the value
* at most -- each set is at most the value
* at least -- each set is at least the value
* between -- changes the value to a min and a max. Each set is intended to be within this range.
* total -- the value represents a target value that all sets combined should collectively add up to. The remaining amount needed to reach the target value based on the current set data will also be displayed. Eg, if the target is 20 and you've done sets of 5, 4, and 3, it will show "8 remaining".
* rest -- can only be used with "time" field. The value represents rest time between sets. 

![setTypes](https://github.com/bstephen1/iron-log/assets/17125707/e4c6ecb4-14f4-47ae-b5dc-cc8f8aea5512)



### Modifiers

Exercises can be fine tuned further with modifiers. A modifier allows you to keep track of tweaks to an exercise that change it enough to be notable for tracking history.

![modifier](https://github.com/bstephen1/iron-log/assets/17125707/2142a103-bca4-400d-b48d-362077765cb9)


### History

History is automatically displayed for each exercise record. Previous records with the same exercise name, set type, and modifiers are fetched. The history record displays recorded sets and any notes. For more detailed history searches and graphs there is a dedicated [history page](https://github.com/bstephen1/iron-log/wiki/Screens#history).

<img width="320" alt="record notes" src="https://github.com/bstephen1/iron-log/assets/17125707/1fa02c06-6e2d-4b00-a85d-f323e60641f1">


### Categories

Exercises can be assigned one or more categories to aid in grouping them. Categories can be defined freely in whatever way makes the most sense for you. 

![categoryFilter](https://github.com/bstephen1/iron-log/assets/17125707/d373b744-a586-45ff-90c7-9cf84755d5d5)


### Notes

Notes can be stored on a record or an exercise. 

Exercise notes will be visible any time that exercise is used. Each note can be given modifier tags to signify if it applies only to certain modifiers. 

<img width="320" alt="exercise notes" src="https://github.com/bstephen1/iron-log/assets/17125707/b007f889-bbf6-49b3-b308-f49d569d760c">


Record notes are visible for a specific record, and can optionally be given a tag to mark a specific set the note applies to. Notes can also be given the "session" tag to propagate the note to all records in the session. 

<img width="320" alt="record notes" src="https://github.com/bstephen1/iron-log/assets/17125707/d09eaee1-304c-4304-9e7e-c14f02b419e2">


### Split weight

Exercises and modifiers can be given a weight value which will automatically be added to the weight for each set. This will split the weight field into plate weight (PW) and total weight (TW), which can both be edited independently and will update each other if one is changed. This can be helpful when using specialty equipment with a nonstandard weight. A specialty 25kg barbell can be given a 5kg weight so all PW numbers match a standard 20kg barbell. 

Additionally, any exercise can be marked as a bodyweight exercise. This will add your latest bodyweight value to the total weight.  

![split weight](https://github.com/bstephen1/iron-log/assets/17125707/8abd82b5-15bb-4c97-be2d-9f642d13df6b)


### Unilateral exercises

Exercises that are only done one side at a time can be marked as unilateral. This allows you to easily specify a side (left/right/both) when performing a set. When the side is set to L or R, adding a new set will switch to the other side automatically. The side does not have to alternate, however -- you can log multiple L or R sides in a row.

<img width="320" alt="unilateral" src="https://github.com/bstephen1/iron-log/assets/17125707/177fea2a-2161-42ab-8010-c244d5d6b743">


### Weigh-ins

Weigh-ins can be classified as either official or unofficial.
* Official: used to track bodyweight accurately. Typically these weigh-ins are performed at the same time of day under similar conditions, to minimize day to day variability.
* Unofficial: can be used to measure weight at the gym when performing a bodyweight exercise, to get a more accurate measure of the exact bodyweight at the time the exercise was done. 

![image](https://github.com/bstephen1/iron-log/assets/17125707/3dc273a0-6e9d-4ccc-a54c-70b34550d82e)


### Units

Units can be stored per-exercise to override global defaults. Changing units for an exercise will only affect that exercise. Changing units will automatically convert existing values to the new unit.

<img width="320" alt="units" src="https://github.com/bstephen1/iron-log/assets/17125707/c60f1b04-de99-4b2a-9cb2-476388e9b09a">


### Rest timer

The rest timer can track rest time between sets, and the total session time. The timer has the following functions:
  * pause 
  * reset: resets rest time to zero
  * stop: resets the timer and turns it off. This will also reset the total session time. 
  * finish: stops timer and shows total session time (sum of all rest times combined)

<img width="320" alt="rest timer" src="https://github.com/bstephen1/iron-log/assets/17125707/3772bf14-ebb4-406d-bdd5-ba7b1391c180">


### Copy session

When a session has no records, you can copy a previous session. 

<img width="320" alt="copy session" src="https://github.com/bstephen1/iron-log/assets/17125707/dfc1cd81-6ac4-41b5-8703-17293e52c79a">
