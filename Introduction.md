# Why?

Support for ExtendScript is a very useful feature. It is available in a range of Adobe Creative Cloud applications: InDesign, Illustrator,...

ExtendScript's usefulness is hampered by the fact that the necessary plumbing to 'get it going' is getting increasingly complex. 

If you're a newbie to ExtendScript, you first have to figure out a whole lot of things before you can finally run your first 'Hello World' script.

JSXSparker is an attempt to make the plumbing 'more invisible' and allow you to be up and running, writing scripts, with just a few clicks. You can ignore most of the baffling details, and script away.

Once you're gaining some familiarity with the environment, you should take time to pick apart JSXSparker.

It was written in such a way that, by merely looking at the code, you should be able to get a sense of what goes where.

# How ?

JSXSparker is NOT a ready-to-run script. 

Instead it is a script template: a bunch of template files that are progenitors to a script.

The workflow is as follows:

1) Get a copy of JSXSparker from GitHub
2) Run the JSXSparkerConfig application. This gives you a configuration dialog, then reads the templates and generates the script for you.
3) (Optional): Detach your JSXSparker directory. This cuts the umbilical cord between your local copy and this Github repository. You now have an independent scripting project with helper scripts at your disposal.
4) Use the facilities of JSXSparker to install your script, run your script, debug your script. JSXSparker knows where to install your script, how to configure VSCode...

Each of these steps is explained in more detail in the [documentation](wiki/JSXSparker-Documentation).

