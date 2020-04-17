# How to use

## Before we start

JSXSparker is set up so it is easy to go back to square 1 and 'start over', which is a useful feature while you're still exploring. Take time to experiment!

JSXSparker is mostly command-line driven. That might be a bit scary at first, but I've done my best to make it as easy as possible. 

Nearly all command-line scripts can be double-clicked in the Finder or in Explorer. You will rarely need to type command lines.

You will see some text-based console windows flash by, and you might need to read and make sense of what's in them. 

That can be disconcerting in the beginning. Console windows tend to be filled with a lot of unimportant gobbledygook, mixed with some small nuggets of useful information.

It will take some getting used to, but after a while, you'll be able to tell what's the useful info and what's the useless fluff being shown in those console windows.

Familiarize yourself with the JSXSparker workflow and go through the motions a few times.

Also keep in mind that JSXSparker has two separate, intertwined parts: a template processing system (JSXSparkerConfig) and a collection of template files.

If you prefer a totally different coding style, nothing stops you from replacing the template files with your own, while still retaining the template processing features offered by JSXSparkerConfig.

## Set up your workstation

In order to follow along with the cookbook below, you need to make sure your computer is set up propery.

1) Preferably, you need to have Adobe InDesign 2020 or higher installed.  It also works with other Adobe Creative Cloud apps, but some of the details will be slightly different: all apps handle ExtendScript slightly differently.

2) You need Visual Studio Code installed

https://code.visualstudio.com/

3) You need the ExtendScript Debugger plugin installed

https://marketplace.visualstudio.com/items?itemName=Adobe.extendscript-debug

## Make a copy of JSXSparker

Visit the Github repository and download JSXSparker. The latest version can always be found at:

https://github.com/zwettemaan/JSXSparker/archive/master.zip

Unzip the archive.

You should now have a directory `JSXSparker-master`. You can rename this to a more descriptive name if you want, or leave it as-is if you're still experimenting.

## Mac Only: dequarantine the JSXSparkerConfig application

By default, the JSXSparkerConfig application will not run correctly on your Mac.

To allow it to function you _must_ run a command line script after unzipping the archive. You need to do this every time you go back to square 1, immediately after you unzip the archive. It only needs to be done once after unzipping. Once it's done, it's done and does not need to be done again until you trash the folder, and start over with a fresh unzip.

Use the Finder to find the `Mac/initialSetupConfigApp.command` icon.

Right-click or Ctrl-click this icon and select 'Open' from the contextual menu.

If a dialog shows up, click 'Open'.

<img src="https://github.com/zwettemaan/JSXSparker/wiki/images/dequarantine.png" width="600">

You can close the Terminal window after the dequarantine is complete.

<img src="https://github.com/zwettemaan/JSXSparker/wiki/images/console.png" width="600">

## Convert the templates into a useful script

Mac: in the Finder, double-click the `Mac/JSXSparkerConfig.app` icon.

Windows: in Explorer, double-click the `Windows\JSXSparkerConfig.exe` icon.

A dialog should appear. In this dialog you can configure some basic elements of the script that will be generated.

<img src="https://github.com/zwettemaan/JSXSparker/wiki/images/config.png" width="600">

When you hover over the setting, some helpful info will be displayed.

For your first run-through, you can leave all the settings as they are and immediately click the _Generate_ button.

Later on, you can start experimenting and change some of the settings. 

## Editing the script

Your starter script has now been generated in the file `run.jsx`. 

Make sure to use a proper text editor (VSCode, Sublime Text, BBEdit, UltraEdit, Notepad++, TextWrangler, Atom, TextMate...). 

Do not use a word processor (MS Word, Pages, TextEdit, WordPad...). 

Open/Save with a word processor will almost certainly change the script in weird and wonderful ways and the script will not run any more.

The script is pre-configured with a VSCode workspace. 

If you have VSCode installed with the optional ExtendScript Debugger, you can simply open the workspace file you find in the VSCode subdirectory.

I am assuming you have Adobe InDesign 2020 installed. If not, the following process will also work using any of the other supported applications, but the details will be slightly different (e.g. InDesign scripts will be run from the Scripts panel, whereas Illustrator scripts will run from the File - Scripts menu).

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

There are multiple ways to do this.

### Installing the script

The first option is to install the script into the application.

For InDesign, this will make the script appear on the Scripts Panel. 

For Illustrator, this will add the script to the File - Scripts menu.

On Mac: In the Finder, double-click the command-line script `Mac/localDebugInstall.command`

On Windows: In Explorer, double-click the command-line script `Windows\localDebugInstall.bat`

The script will now be available in the application and you can run it by double-clicking `run.jsx` or selecting the script name from the File - Scripts menu.

Note that JSXSparker is using symbolic links: the script is NOT copied to the Scripts Panel directory. Instead, the Scripts Panel directory will contain a symbolic link to the script inside the JSXSparker-master directory. 

By not making a copy of the script, we can avoid ending up with two separate copies of the script which can cause a lot of confusion.

### Removing the script

After testing, you might want to remove the script from the Scripts Panel or Scripts menu item. 

To do that, double-click `Mac/clean.command` or `Windows\clean.bat`

### Running the script from VSCode

We can also debug and run the script from the debugger, without needing to install it.

In VSCode open the workspace file VSCode/JSXSparker.code-workspace file. 

You can click the 'debugger' icon. You should then see a JSXSparker debug configuration. Click the green arrow to run in the debugger.




