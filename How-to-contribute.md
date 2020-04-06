#### Welcome to contribution page :wave:!!! :tada::tada::fireworks::fireworks::confetti_ball:

So you're interested to teach Gabot a lesson?? Or you want to know how Gabot works?? Or just want to help but not sure how!? Well, even if you are here just to read the page it's a pleasure to have you here!!:two_hearts:

Gabot is not perfect, and it would never be! But despite of that, Gabot loves to learn a lesson from you!! And that's how Gabot growing to be better! :satisfied:

You don't need to be ace on programming nor have any knowledge about machine learning, AI, math, ... (you mention it). We are open to **ANY** contribution!:open_hands:

You can read along or just click one of the list below to jump on the part you want to know.

## Index

* [Requirements](#requirements)
* [Start contributing](#start-contributing)
   * [Testing](#testing)
   * [Suggestion](#suggestion)
   * [Documentation](#documentation)
   * [Developing](#developing)
* [Contributor](#contributor)

## Requirements
* Internet connection
* Kindness
* Human brain
* Motivation

## Start Contributing

As you can see, there is no expert requirement to contribute. After all, _contribution is a good deed one need to appreciate._:ok_hand:

Still, you need to know how to git because that's how you can contribute. You can learn from any website or watch any youtube video about git. Especially about how to **[Pull Request](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request)** and **[Create Issue](https://help.github.com/en/github/managing-your-work-on-github/creating-an-issue)** on Github.

### Testing

Let's start with the easiest way to contribute. Testing. Yeah, you know it. All you need to do is just grab your phone, install the app, add Gabot then spend all your day with Gabot.

Your main quest here is to find what's gone wrong and how could it go wrong by **[creating issue](https://help.github.com/en/enterprise/2.16/user/github/managing-your-work-on-github/creating-an-issue)**.

Here are some points you need to follow to create issue:
* **Explain the problem as clear as possible** or you can answer these questions to help you explain it
   1. What's gone wrong?
   2. How it happened?
   3. How should it works?
   4. What is the potential impact of the problem?

* **Include screenshot/GIF if possible** One picture worth a thousand words. It would help you to explain and help us to understand.
* **Give suggestion** if you know how to solve it but have no time to commit your code, you can include a [snippet of code](https://help.github.com/en/github/writing-on-github/basic-writing-and-formatting-syntax#quoting-code) on your issue. (optional)

### Suggestion

So you already a user? A veteran user?? You might find something that's quite _something_, uh? If you think that could be an improvement for Gabot you can give your suggestion by **[creating issue](https://help.github.com/en/enterprise/2.16/user/github/managing-your-work-on-github/creating-an-issue)**.

Just tell us:
   1. What is your idea?
   2. How is Gabot currently?
   3. What could be better?
   4. What is step-by-step to achieve that?

Suggestion here is very general. You want to make a logo for Gabot? That's a good suggestion! Have an idea about acronym of GABOT? Great! I'm expecting that! Or you're expecting a new feature from Gabot? Spit it out!

### Documentation

No coding no problem! You can help with documentation as well! You might find some (or many) misspelled words or grammar, or whatever it is. It's your chance to contribute! Even though you only add '**,**' (comma) it has a HUGE impact for everyone who read this! Yet you need to learn a bit about [**Markdown**](https://help.github.com/en/github/writing-on-github/basic-writing-and-formatting-syntax). It's not that hard, give it a time :relaxed:

If you have a basic knowledge of programming, you can also add comment on every line of code you understand or even just fix a typo!

There are 3 types of documentation:

#### Markdown

If you want to edit a markdown file, just follow these steps:
1. [Move to branch `docs/markdown`](https://github.com/CEB2017/Gabot/tree/docs/markdown)
2. Click one of **.md** file you want to edit
3. Click <img src="https://github.com/primer/octicons/blob/master/icons/pencil.svg" /> icon
4. Start editting
5. After you finish, describe your change on commit message
6. Click **commit changes**
7. Create a pull request

When creating pull request, you need to explain these:
1. What did you add/change?
2. How was the documentation before and after added/changed?

#### Wiki

If you want to add/edit wiki, this [link](https://help.github.com/en/github/building-a-strong-community/adding-or-editing-wiki-pages) is a good place to start.

> Only member of organization that could add/edit the wiki page.

#### Program

If you want to add/fix comment in a program, here are the steps you need to folow:
1. Clone the repo by running `git clone https://github.com/CEB2017/Gabot.git`
2. Create branch `docs/program` on your local repo
3. Checkout to your new branch by running `git checkout docs/program`
4. Start to write/fix documentation
5. Add all your change and write commit message
6. Push your change by running `git push origin docs/program`
7. Create a pull request

When creating pull request, you need to explain these:
1. What did you add/change?
2. How was the documentation before and after added/changed?

> Only member of organization that could directly push to the branch, you need to fork the repo if you are not one.

### Developing

Ah, hello there!:wave::wave: Gabot is looking for you! Have you noticed that Gabot is speak in `Python`? Yeah, ain't it easy to learn? Gabot loves it.

Before we start, these are the requirements you need:
* [Python 3.6](https://www.python.org/downloads/) or later
* [Heroku-CLI](https://devcenter.heroku.com/articles/heroku-cli#download-and-install)
* [LINE Chat Messenger](https://line.me/en/download) (mobile or desktop)

All set! We're good to go!

Make sure you already installed Heroku, then run this on your terminal or else:

```
heroku logs --tail -a gabot-dev
```

It will launch a browser and redirect you to Heroku login page. Input email and password

Login success? If yes, close the browser.

You will see your terminal is full of colorful line. It's your application logs and you will need it during development.

Now you need to follow these steps:

1. Clone/fork the repo on `master` branch
2. Create a new branch `test` on your local repo
3. Checkout to your new branch
4. Start developing
5. Add your changes and write commit message
6. Push your change by running `git push origin test`

When you're already push to repo, it will automatically deploy your change.
You will see on application logs that heroku is building your application

Wait until it said _build succeeded_

Then you can open your LINE Messenger to test your change.

> Please contact one of [contributor](#contributor) to ask for detail

## Contributor

#### Maintainer

* [CEB17](https://github.com/CEB17)

#### Developer

* [KY64](https://github.com/KY64)
   * Discord: KY64#2042