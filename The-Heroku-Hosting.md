<div align="center">
<h1>HOSTING YOUR BOT</h1>
</div>


## How to keep my bot up 24/7?

After writing your code and after running it successfully on your local machine, its time to host it on a cloud platform

### What is a cloud platform?

Well they are typically hundreds and hundreds of computers in underground bunkers that will host your code or rather anyone's code or software at a given price or for free. Some of the examples are Google Cloud, Amazon Web Services, Heroku etc.

### Where will I be hosting my code?

This tutorial will cover the steps to host your bot on the Heroku platform. Heroku provides 550 free hours per **dyno** (don't worry about that term yet) and it gives an additional 450 hours if you verify your credit card. Usually Heroku puts your apps hosted for free to sleep after 30 minutes of inactivity but Discords continuous HTTP requests keeps the bot alive indefinitely.


***

<div align="center">
<h1>STARTING STEPS</h1>
</div>

**Important steps before you upload your code to Github**
1. In your `index.js` folder you may have a `bot.login("<TOKEN>")`remove that, including the quotes and replace it with `process.env.TOKEN`
2. Same with the other tokens you may have. For example if you are using the Tenor API their token should be replaced with `process.env.TENOR`
3. While uploading the code to Github you can keep it private or public, it doesn't matter. If you wanna show the world your code keep it public if not keep it private

_Your `process.env` variable can have anything after that, but it needs to be different from the other environment variables_

**Hosting**
* #### Create an account on [Heroku](https://heroku.com)

***

![Create account page](https://github.com/anjannair/Rufus-Discord-Bot/blob/master/images/Screenshot%20(47).png)

***

* #### After verifying all your details on Heroku, create a new app

***

![New app page](https://github.com/anjannair/Rufus-Discord-Bot/blob/master/images/Screenshot%20(45).png)

***

* Link your Github account to your Heroku account

* Select the Github option
