## Index
* #### [Command List](#command-list-1)
* #### [Build Bot](#build-bot-1)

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

### Create channel

1. Login to [LINE developer page](https://account.line.biz/login?scope=line&redirectUri=https%3A%2F%2Fdevelopers.line.biz%2Fconsole%2F)
2. Register as developer (for first login)

You need to be registered as developer to build a bot.

<img src="https://developers.line.biz/assets/img/developer-registration.a4de235a.png" width="600"/>

3. Create new provider

The provider is the entity that offers your app.

<img src="https://developers.line.biz/assets/img/create-provider.073f6726.png" width="600"/>

4. Create channel

Choose **Messaging API** to build a bot then you will be redirected to following page

<img src="https://developers.line.biz/assets/img/create-channel.8391d8a0.png" width="600" />

5. If you're done, you will see your channel has been created

<img src="https://developers.line.biz/assets/img/console-home.4604ff81.png" width="600" />

> For more details, read [here](https://developers.line.biz/en/docs/messaging-api/getting-started/)

### Create Database on MongoDB Atlas

> Gabot needs database as its memory, so is human needs a brain as his memory.

Follow this [link](https://docs.atlas.mongodb.com/getting-started/)

### Deploy to Heroku

1. Fork this repository

<img src="https://github-images.s3.amazonaws.com/enterprise/2.13/assets/images/help/repository/fork_button.jpg" width="300" />

2. Login on [Heroku](https://www.heroku.com/)
3. Create app on Heroku

<img src="https://miro.medium.com/max/1400/1*tG8LpPdzHkK96GdAiceajQ.png" width="800" />

4. On _Deployment method_ click **Connect to Github**
5. Type the repo name then click **Search** or press _Enter_
6. Click **Connect** on your forked repo
7. Click **Enable Automatic Deploy** (optional)
8. Before you deploy the app, scroll up then go to **Settings** tab
9. On _config vars_, click **Reveal Config Vars**
10. On KEY form, type `LINE_CHANNEL_ACCESS_TOKEN`
11. Fill the VALUE with your channel access token.

<img src="https://github.com/line/line-bot-sdk-java/raw/master/sample-spring-boot-echo/_assets/line-bot-configuration.png?raw=true" width="800" />

12. After that, click **Add**
13. Repeat step 10, replace the KEY with `LINE_CHANNEL_SECRET` and VALUE with your channel secret
14. Add KEY `HOST_URL`, fill the VALUE with your application link (example: `https://application.herokuapp.com`)
15. Add KEY `BOTNAME`, fill the VALUE with your bot name starts with `@` (example: `@Gabot`)
19. Scroll up, go back to **Deploy** tab
20. Scroll down, then click **Deploy Branch**
21. Last, you need to set the webhook by following this [link](https://developers.line.biz/en/docs/messaging-api/building-bot/#setting-webhook-url)