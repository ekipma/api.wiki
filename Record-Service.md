
There are 3 types of records: **Pay**, **Turn**, and **Plan**.  

A record basically has `title`, `description`, `author`, `assignee`, `list of assignees` and the `group` which the record may belong to or not.  

In `private` records, the list of assignees is not visible to all people.

## CreateRecords

There can be various record inputs:

1. **Payment:** It will divide the `total` paid to the number of assignees and creates record for each **user<->friend** with the `amount` calculated. This helps to improve privacy and easier management.  
There is 2 types of payment records: **Normal Pay** and **Repay**.  

    > In case of debt repay: it only accepts **one** assignee, this record should include all the previous record ids which has not yet been repaid by anyone. The `total` is calculated by client and can be reviewed by the user to verify and accept it if correct. (no calculations is done by the back-end, the sum is calculated by sender and receiver separately, so both can verify correctness of the calculations, in further versions we will have custom total repaid in case of agreement between 2 user).

```
author  |                                        |   records   |  assignees
______________________________________________________________________________________

                                                   (record-10)
                                              ------------------> user1 (optioanl)
                                            /      (record-11)
user1 -------------------> backend -----------------------------> user2
         (pay inputs)                       \      (record-12)
              |                               ------------------> user3
              |                                \   (record-13)
              |                                  ---------------> user4
              |       ____________ 
              |      | total      |
               ----> | assignees  |
                     |____________| 

                                                   (record-14)
user4 -------------------> backend -----------------------------> user1
        (repay inputs)
              |
              |       ____________  
              |      | total      | 
               ----> | assignees  | 
                     | will_repay | 
                     |____________| 


```

2. **Turn:** For turn-based activities, only one record is made for all assignees, the author of the record is the first person who the turn is assigned to. Client app will remind related user to do his task based on `time period` interval.

```
author  |                                        |   records   |   assignees (must include author)
__________________________________________________________________________________________________

                                                   (record-20)
                                              -------------------> user1 (assignee)
                                            /      (record-20)
user1 -------------------> backend ------------------------------> user2 (next)
         (turn inputs)                      \      (record-20)
              |                               -------------------> user3
              |                                \   (record-20)
              |                                  ----------------> user4
              |       _________
              |      | period  | 
               ----> |_________| 
```

3. **Plan:** Like turn, only one record is created. This record has a `location` and a `due time` for the upcoming event assigned to a group of people. Client app will manage notifications and scheduling.

```
author  |                                        |   records   |   assignees (must include author)
__________________________________________________________________________________________________

                                                   (record-30)
                                              -------------------> user1
                                            /      (record-30)
user1 -------------------> backend ------------------------------> user2
         (plan inputs)                      \      (record-30)
              |                               -------------------> user3
              |                                \   (record-30)
              |                                  ----------------> user4
              |       ____________  
              |      | location   | 
               ----> | due date   | 
                     |____________| 
```

## RecentRecords

This method is used to fetch recently `updated/deleted` records after the `last time` fetched. It simply accepts "most recent record update time" from client, and returns a stream of recently updated/deleted records after that time.

## AcceptRepay

When a **repay record** is received, the user can review and accept the repay by this method. After this method is called, all the related `will repay` records of the **repay record** will have their `repaid by` field updated to the *id of the repay record. Additionally, the **repay record** itself will be `repaid by` its own id, so that the numbers are canceled in total.  

## SubmitTurn

After submitting a turn, the next person on the `assignees` list would be the `assignee` of the turn activity record. Also the `iteration` field would increase by **+1**.  
