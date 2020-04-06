## Index
* #### [Command List](#command-list)
* #### [Build Bot](#build-bot)

## Command list

### Help

   `?help` : List bot commands

<img src="https://github.com/CEB2017/Gabot/blob/master/pic/Help-group.jpg" width="260" />
<img src="https://github.com/CEB2017/Gabot/blob/master/pic/Help-personal.jpg" width="260" />

### Reminder

* #### Group

   `--your message-- #reminder` : Create reminder in group chat

   `?reminder` : List reminder in group chat

<img src="https://github.com/CEB2017/Gabot/blob/master/pic/Group%20reminder.jpg" width="260" />
<img src="https://github.com/CEB2017/Gabot/blob/master/pic/List%20group%20reminder.jpg" width="260" />

* #### User

   `--your message-- #todo` : Create reminder in personal chat

<img src="https://github.com/CEB2017/Gabot/blob/master/pic/Todo%20reminder.jpg" width="260" />

### Get Member's ID and Fullname

* #### Group

   `?nrp --member's nickname--` : Get member's ID

   `?nrp --member's ID--` : Get member's fullname based on specified ID

   `?fullname --member's nickname--` : Get member's fullname

<img src="https://github.com/CEB2017/Gabot/blob/master/pic/NRP%20n%20fullname.jpg" width="260" />

### Schedule

* #### Group

> You can replace _**jadwal**_ with _**schedule**_

Create/Update schedule

```
/set jadwal
[--day--]
--schedule--
```

<img src="https://github.com/CEB2017/Gabot/blob/master/pic/Set%20schedule.jpg" width="260" />

Delete schedule

```
/unset jadwal Senin
```

<img src="https://github.com/CEB2017/Gabot/blob/master/pic/Delete%20schedule.jpg" width="260" />

List schedule

```
?jadwal
```

<img src="https://github.com/CEB2017/Gabot/blob/master/pic/Get%20schedule.jpg" width="260" />

List schedule on specified day

```
?jadwal --day--
```

<img src="https://github.com/CEB2017/Gabot/blob/master/pic/Get%20schedule%20on%20specified%20day.jpg" width="260" />

## Build Bot

