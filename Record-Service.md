#Methods

### CreateRecords

There are 3 types of records: [[Pay|Pay Record]], [[Turn|Turn Record]], and [[Plan|Plan Record]].  
A record basically has `title`, `description`, `author`, `assignee`, `list of assignees` and the `group` which the record may belong to or not.  

In `private` records, the list of assignees is not visible to all people.

There can be various record inputs:

1. Payment: It will divide the `total` paid to the number of assignees and creates record for each `user<->friend` with the `amount` calculated. This helps to improve privacy and easier management.

1. Turn: For turn-based activities, only one record is made for all assignees, the author of the record is the first person who the turn is assigned to. Client app will remind related user to do his task based on `time period` interval.

1. Plan: Like turn, only one record is created. This record has a `location` and a `due time` for the upcoming event assigned to a group of people. Client app will manage notifications and scheduling.
