# How to use

NOTE: This project is current an alpha version. A fair number of things are still unfinished.

## Before we start

### About

_JSXSparker_ is about hitting the ground running. It comes in handy when you start a new scripting project: get the basic scaffolding up in no time. And for beginners, it's about getting your feet wet with ExtendScript scripting. 

It allows you to ignore a lot of technical 'plumbing' and go straight to the core. A few clicks, and you'll be writing scripts, without worrying about how to set things up. Even a newbie can go from downloading _JSXSparker_ to running their first script in less than a minute.

### Poke and Prod

_JSXSparker_ is designed to make it is easy to go back to square 1 and 'start over'. This is a useful feature while you're still exploring. Take time to experiment!

### Command Line The Easy Way

_JSXSparker_ is mostly command-line driven. That might sound scary, but you'll see it is not a big deal. I've done my best to make it as easy as possible.

Nearly all command-line scripts can be double-clicked in the Finder or in Explorer. You will rarely need to type command lines into a console window.

The advantage of using command-line scripts is that you can inspect them with a text editor. I've written them to be self-explanatory. Even if you don't fully understand what's going on, you'll often be able to get the gist of what is going on by reading the command line scripts in a text editor.

### Hold Your Horses - It Is Not a Script ...Yet.

Take note that _JSXSparker_ is NOT a starter script. It is a _precursor_ to a starter script. 

_JSXSparker_ is a template that can be customized to become a starter script with a few clicks. 

Immediately after you get hold of _JSXSparker_, there is no script to run yet. 
You first need to go through a configuration step, and only then will the script be ready to run.

### Console Windows

As you go through the motions, you will see some text-based console windows flash by, and you might need to pay attention and read and make sense of what's in them. 

That can be disconcerting in the beginning. Console windows tend to get filled with a lot of unimportant gobbledygook, mixed with some small nuggets of useful information.

It will take some getting used to, but after a while, you'll be able to tell the difference between what is the useful info and what is the useless fluff being shown in those console windows. I've tried to make relevant info as obvious as possible, e.g. by adding white space to the console output.

### Rinse, Repeat

To start off, familiarize yourself with the _JSXSparker_ workflow and go through the motions a few times: download from Github, unzip, set up, run... rinse, repeat.

### Template Processing System

Note that _JSXSparker_ has two separate, intertwined components. 

On the one hand, it is a set of templates - pre-written script code that you can use. 

On the other hand, less obvious, it also includes a template processing system (_SparkerConfig_). 

These two components are quite separate from one another. If you prefer a totally different coding style, nothing stops you from replacing or tweaking the template files to make them your own, while still retaining the template processing features offered by _SparkerConfig_.

## Set up your workstation

In order to follow along with this cookbook, you need to make sure your computer is set up properly.

1) Preferably, you need to have _Adobe InDesign 2020_ installed.  It also works with other Adobe Creative Cloud apps and versions, but some of the details will be different: all apps handle ExtendScript slightly differently.

Note: work in progress. I've got InDesign, Illustrator, InCopy, Dreamwaver, Bridge, Photoshop, Premiere Pro covered. More apps soon.

2) If you want to debug, you need _Visual Studio Code_ installed

https://code.visualstudio.com/

3) For debugging, you need the _ExtendScript Debugger_ plugin installed into _Visual Studio Code_

https://marketplace.visualstudio.com/items?itemName=Adobe.extendscript-debug

Note: if you are using a Mac with an M1, M2... processor (instead of an x86), you MUST run Visual Studio in Rosetta mode: right-click the VSCode application in the Finder, and click the checkbox to run it under Rosetta.

## Make a copy of _JSXSparker_

Visit the Github repository and download _JSXSparker_. 

The latest release version can be found at:

https://github.com/zwettemaan/JSXSparker/archive/release.zip

If you want to live dangerously, the latest (possibly unstable) version can be found at

https://github.com/zwettemaan/JSXSparker/archive/master.zip

This master version is what I am currently working on, and might or might not work as expected. 

Unzip the archive.

You should now have a directory `JSXSparker-release` or `JSXSparker-master`. 

You can rename this directory with a more descriptive name if you want, or you can leave the name as-is, especially when you're still experimenting.

## Mac Only: dequarantine the _SparkerConfig_ application

Straight after being unzipped, the _SparkerConfig_ application will not run correctly on your Mac.

To allow it to function you _must_ run a command line script straight after unzipping the archive. 

Use the Finder to find the `Mac/initialSetupConfigApp.command` icon.

Right-click or Ctrl-click this icon and select 'Open' from the contextual menu.

If a dialog shows up, click 'Open'.

<img src="https://github.com/zwettemaan/JSXSparker/wiki/images/dequarantine.png" width="400">

You need to do this every time you 'go back to square 1', i.e. immediately after you unzip the archive. 

It only needs to be done once after unzipping, and once it's done, it's done and does not need to be done again until you trash the folder, and start over with a fresh unzip.

You can close the Terminal window after the dequarantine is complete.

<img src="https://github.com/zwettemaan/JSXSparker/wiki/images/console.png" width="600">

## Windows-only: Get Past Scary Dialogs

When running the config app or some of the .bat files, Windows will be somewhat uncooperative.

You'll get things like this thrown at you:

<img src="https://github.com/zwettemaan/JSXSparker/wiki/images/whot.png" width="600">

Click _More Info_, then _Run Anyway_

<img src="https://github.com/zwettemaan/JSXSparker/wiki/images/arighty.png" width="600">

## Convert The Templates Into a Useful Script

Mac: in the Finder, double-click the `Mac/SparkerConfig.app` icon.

Windows: in Explorer, double-click the `Windows\SparkerConfig.exe` icon.

A dialog should appear. In this dialog you can configure some basic elements of the script that will be generated.

<img src="https://github.com/zwettemaan/JSXSparker/wiki/images/config.png" width="600">

When you hover your mouse cursor over a setting, some helpful info will be displayed.

For your first run-through, you can leave all the settings as they are and immediately click the _Generate_ button. Later on, you can start experimenting and change some of the settings. 

## Editing the script

Your starter script has now been generated in the file `run.jsx` in the top-level directory of JSXSparker.

To edit the scripts, make sure to use a proper text editor (e.g. VSCode aka. Visual Studio Code, Sublime Text, BBEdit, UltraEdit, Notepad++, TextWrangler, Atom, TextMate...). 

Do not use a word processor (e.g. MS Word, Pages, TextEdit, WordPad...). 

Open/Save with a word processor will almost certainly change the script in weird and wonderful ways and the script will not run any more (e.g. straight quotes might become curly quotes and that's immediate death to your script).

The script generated by _SparkerConfig_ is pre-configured with a VSCode workspace. 

If you have VSCode installed with the optional ExtendScript Debug plugin, you can simply open the workspace file you find in the _VSCode_ subdirectory.

I am assuming you have Adobe InDesign 2020 installed. 

If not, the following process will also work using any of the other supported applications, but the details will be slightly different (e.g. InDesign scripts will be run from the Scripts panel, whereas Illustrator scripts will run from the File - Scripts menu).

`run.jsx` will be similar to:
```
//@target InDesign

//@include "jsx/runtime.jsx"

main();

function main() {
	
	JSPK.initScript();

	// Your code here...
	alert("Hello World");

}
```
Change the script to read:
```
//@target InDesign

//@include "jsx/runtime.jsx"

main();

function main() {
	
	JSPK.initScript();

	var name = prompt("What is your name");
	if (name != "") {
		alert("Hello " + name);
	}

}
```
## Running the script

There are two easy ways to do this. The first option works in cases where you have _not_ installed _VSCode_.

### Installing the script

The first option is to install the script into the application.

For InDesign and InCopy, this will make the script appear on the Scripts Panel. 

For Illustrator, this will add the script to the _File - Scripts_ submenu.

For Photoshop, the script will be under a submenu (Scripts, Automation...) of the _File_ menu.

For Bridge, the script will be visible for double-clicking in the Bridge main window.

For Premiere Pro, the script will be available in the _Window - Extensions - Rorohiko Script Runner_

On Mac: In the Finder, double-click the command-line script `Mac/localDebugInstall.command`

On Windows: In Explorer, double-click the command-line script `Windows\localDebugInstall.bat`

The script will now be available in the application. You can run it from within the application (e.g. double-click on scripts panel or select it from a menu).

Note that _JSXSparker_ is using symbolic links: the script is NOT copied to the app-specific scripts directory. 

Instead, the app-specific directory will contain a symbolic link to the script inside the _JSXSparker-master_ directory. 

By NOT making a copy of the script, we can avoid ending up with two separate copies of the script, which could cause a lot of unnecessary confusion.

If you make a change to the script, that change will immediately take effect as soon as you save the script file.

### Removing the script

After testing, you might want to remove the script from the app-specific script directory. 

To do that, double-click `Mac/clean.command` or `Windows\clean.bat`

### Running the script from VSCode

We can also debug and run the script from the debugger, without needing to install it.

In VSCode open the workspace file `VSCode/JSXSparker.code-workspace` file. 

You can then click the 'debugger' icon. You should then see a _JSXSparker_ debug configuration. Click the green arrow to run in the debugger.




