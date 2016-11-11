So we managed too get a popupscreen with some info but no dice roller ;-(
True but we are not finished yet.

So what to do if somethings went wrong and you got the error window?
Well that is where the log comes in.

take a look at your Kodi workspace in notepad++ and there it is the log file. 
The walhalla of information.

If you have just ran the addon from lesson 1 then you will find this line at the bottom.

> 09:21:38 T:6504  NOTICE: diceroller

The reason is simple i added a line in addon.py to write to the log each time it is launced.
So open addon.py in notepad++ and find it on line 22 xbmc.log(__addonname__)

Personally i don't use notepadd++ to read the logs. I use [baretail](https://www.baremetalsoft.com/baretail/) instead.
Reason is that you can monitor multiple logs and highlight on words like diceroller in magenta

***

A thing to consider is at this moment that is that i don't want to write to the log when i use the program only for rolling dices. But i do want it for my development. So here the settings.xml comes in place where i can put writing to the log on and off.

take a look at /resources/settings.xml where i already added 2 settings

<settings>
	<category label="32000">
		<setting type="sep"/>
		<setting id="32003" type="text" label="32003" default="2"/>
		<setting type="sep"/>
		<setting id="32004" type="bool" label="32004" default="0"/>
	</category>
</settings>

to access it from addon.py I invoke the following lines

__plugin__ = 'script.diceroller.game'
__settings__  = xbmcaddon.Addon(__plugin__)
__bLogging__  =__settings__.getSetting("32004")

and modify the "writelog" line to:
  
if __bLogging__ == "true":xbmc.log(__addonname__)

So now the functionality is added to only log when i activate it in the addon setting

But still missing variable names thats because the language file is not created yet.

copy the strings.po from the example addon to in /resource/English/

modify the header and add following lines


msgctxt "#32000"
msgid "General"
msgstr ""

msgctxt "#32003"
msgid "Number of players"
msgstr ""

msgctxt "#32004"
msgid "Debugging"
msgstr ""

Open the addon settings again an see that the variables are now named.

[INSERT PICTURE]

I see you thinking when is he going to roll the dice.
well that is the easy part.
adapt the dialog to the following code
dice1 = random.randint(1, 6)
dice2 = random.randint(1, 6)
total = dice1+dice2
line1 = str(dice1) + " and " + str(dice2)
line2 = "With a total of " + str(total)
xbmcgui.Dialog().ok(__addonname__, "You rolled", line1, line2 ) 

and there you go a working diceroller

[INSERT PICTURE]

I know that we hardcoded text that should be in the strings.po, but he i have to leave something for you to. right?




 




















