**Welcome to our wiki team!**

Here you will learn how to coding with our team!
If you want to join in our team, contact us => [Ent33r](https://t.me/Ent33r)
Work with us is so easy!

First of all write your information in the first part of the base
Here is an example:


`'''
LorxTeam
Created: Ent33r
Date: Feb 20 2020
'''`

Next, in the second part, write some lines about your plugin that you will develop, in front of:

`Info about plugin:`

We got to the main part of the story! => Importing part
In this part of base, you will import all library or modules that you need. But important is some imports is required.
Those are:

`from telegram.ext import Updater #Blank`

You can import your required modules and classes from telegram library separately with a separate import Or write them in the `#Blank`.

In the fourth part, you should put your plugin method under the `#Start of your methods plugin`.
**NOTE** that using `@run_async` is necessary, because we're going to have a fast and powerful bot!

read more about [run_async](https://github.com/python-telegram-bot/python-telegram-bot/wiki/Performance-Optimizations)

And last part:
Here you should add your plugin method as a handler to `up` object that imported from `base`
There is the example:

`up.dispatcher.add_handler(echo)`

The End
All you need for working with us!
There is an complete [Example](https://github.com/LorxTeam/Base/blob/master/example/example.py) for fix problems and understanding better.

**Good Luck:)**

Developed By [Ent33r](https://t.me/Ent33r)