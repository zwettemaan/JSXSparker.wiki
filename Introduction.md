# Why?

Support for ExtendScript is a very useful feature. It is available in a range of Adobe Creative Cloud applications: InDesign, Illustrator,...

ExtendScript's usefulness is hampered by the fact that the necessary plumbing to 'get it going' is getting increasingly complex. 

If you're a newbie to ExtendScript, you first have to figure out a whole lot of unrelated things before you can finally run your first 'Hello World' script.

Without _JSXSparker_, you need to have a fair bit of understanding in two separate, but intertwined subject areas: 
- how to script
- how to run/install/debug 

With JSXSparker, you can postpone learning about _how to run/install/debug_, and concentrate on _how to script_ straight away.

Later, in your own time, you can use _JSXSparker_ as an educational tool, to learn more about the _how to run/install/debug_.

In other words: _JSXSparker_ is an attempt to make the plumbing 'more invisible' and allow you to be up and running, writing scripts, with just a few clicks. You can ignore most of the initially baffling details, and just start scripting right away.

_JSXSparker_ was written in such a way that, by merely looking at the helper scripts code, you should be able to get a good sense of what goes where.

# How ?

_JSXSparker_ is NOT a ready-to-run script. 

Instead it is a script template: a bunch of template files that are progenitors to a script.

The minimum requirements to use _JSXSparker_ are: an Adobe Creative Cloud application, and a text editor. That's enough to get going.  

But _JSXSparker_ works best when you also have Microsoft <a href="https://code.visualstudio.com/">_Visual Studio Code_</a> and the Adobe's <a href="https://marketplace.visualstudio.com/items?itemName=Adobe.extendscript-debug">_ExtendScript Debugger_<a> plugin installed. Both are free to install and use.

The workflow is as follows:

1) Get a copy of _JSXSparker_ from GitHub
2) Run the included _SparkerConfig_ application. This gives you a configuration dialog, then reads the templates and generates the script for you.
3) (Optional): Detach your _JSXSparker_ directory. This cuts the umbilical cord between your customized local copy of _JSXSparker_ and this Github repository.    
You now have an independent scripting project with a set of useful helper scripts at your disposal, ready to go.
4) Use the facilities of _JSXSparker_ to install your script, run your script, debug your script. _JSXSparker_ knows where to install your script, how to configure VSCode...

Each of these steps is explained in more detail in the [documentation](JSXSparker-Documentation).

