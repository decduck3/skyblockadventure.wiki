# Creating the files
To start a bot, create two files:
* auth.json
* bot.js  

First, `auth.json`:  
```
{
    "token": "placeholder"
}
```  
Replace placeholder with the token you get from the bot page on [Discord Developer Portal](https://discord.com/developers/applications/)  
  
In `bot.js`:  
```
var Discord = require('discord.io');
var logger = require('winston');
var auth = require('./auth.json');
// Configure logger settings
logger.remove(logger.transports.Console);
logger.add(new logger.transports.Console, {
    colorize: true
});
logger.level = 'debug';
// Initialize Discord Bot
var bot = new Discord.Client({
   token: auth.token,
   autorun: true
});
bot.on('ready', function (evt) {
    logger.info('Connected');
    logger.info('Logged in as: ');
    logger.info(bot.username + ' - (' + bot.id + ')');
});
bot.on('message', function (user, userID, channelID, message, evt) {
    if(message == "hello"){
        bot.sendMessage({
            to: channelID,
            message: "Hi."
        });
    }
});
```  
This is the most basic bot code. When you send the message "hello" is responds "Hi."
# Running the bot
To run a bot, you need `node.js`. Download [here](https://nodejs.org/en/download/)  
But before you can run it, there are a couple things you need to do. Open up a terminal, and use the `cd` command to navigate to your bot's folder. Now enter these two commands:
```
npm i discord.io
npm i winston
```
All done! Now you can run:
```
node bot.js
```