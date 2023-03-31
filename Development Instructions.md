# Introduction: So You Want To Contribute? Great!
Thanks for your interest in contributing to the SCED Tabletop Simulator mod.  This document outlines our project structure and provides instructions for getting started.  If you’re new to TTS or modding and don’t understand some of the terminology, we’ve provided some helpful tips at the end.

## Why GitHub?
TL;DR: Source control is good.

Longer version: Source control provides stability, enables collaboration, and ensures backups.  This structure also makes development within the mod easier.  By separating scripts from the TTS save there’s less risk of losing work due to the quirks in TTS’s save system.

## Do I Have To Use GitHub?
If you are submitting changes to code or new objects with code, yes.  Custom content such as alternate cards or scenarios shouldn’t need it, but any code or scripts will now be stored in GitHub.

# Source Control Setup
Not everything in the mod will be in the GitHub repository.  Here’s what should and should not be put in source control

## In GitHub
* Large or complex scripts
* Scripts used by multiple objects (such as the damage counters on each playmat)
* Customized utility object scripts
* Scripts which use helper code (such as positional definition constants)

## Not in GitHub
* The main mod save file (JSON), including content such as cards, etc.
* Small objects with simple standalone scripts (less than 20 lines or so)
* Unchanged uses of common utility object scripts such as memory bags
* Most objects which live in memory bags

## Who Can Contribute?
Anyone!  We welcome contributions from anyone inspired to do so.  Approving pull requests (which will accept your changes into the mod) is limited to active contributors in order to avoid the potential for abuse.  Contributors will happily review and accept your changes though, and we’ll be actively promoting people to full contributors after they’ve made a few submissions.

## What Do We Expect?
We want everyone who wants to contribute to do so, whether you’ve got a background in programming or not.  There are a few guidelines which, while we won’t be obsessive about, we do request you try and follow:

* Comment your code.  A basic software practice that helps everyone who has to work on your code after you, add comments explaining what the file is for and what it does.  Comment each function in your code so it’s easy for others to understand, listing input parameters, output results, and details of how it functions.
* Code style: Lua does not have a standard coding style, but we ask that you use a two-space indent and camelCase naming convention, as these are what TTS uses in its APIs and examples.

# Setting Things Up
Working with the mod in GitHub requires the use of an external editor with a plugin specifically for TTS.  Atom is the semi-official TTS editor, and these instructions are for that.  There is also a TTS plugin for VS Code.  **_Please do not use VS Code to work on the SCED mod._**  ****IMPORTANT: This guideline is being reevaluated in light of the announcement that Atom is being discontinued.  Stay tuned!**** There are incompatibilities between the Atom plugin and VS Code plugin.  We’ve been in contact with the author of the VS Code TTS plugin and these should be resolved soon(™).  Once they are we will remove this limitation and you can use whichever editor you prefer.

These instructions are for someone new to Atom and GitHub; if you’re familiar with source control and have your own way of doing things, have at it!

## Installing Atom
The TTS documentation at https://api.tabletopsimulator.com/atom/ provides instructions for installing Atom and the TTS Plugin.

Note: You can use VS Code with the TTS Lua extension instead. Most of the following steps will be slightly different, but very similar.

## Installing GitHub
Atom provides a basic GitHub module, so no external installation is required.  GitHub does have desktop or command line clients available which can be used instead if you prefer, but we’ll be focusing on what’s included in Atom so no additional steps are required.

## Clone the SCED Repository
Once Atom is running, the first step is to set up your local version of the repository.  Do the following: 

1. Open the Git and GitHub panels by pressing **Ctrl+Shift+8**, and then **Ctrl+Shift+9**.
2. Open Atom’s command palette by pressing **Ctrl+Shift+P**
3. Type `GitHub:Clone` and hit enter, or select it from the dropdown
4. Enter the repository name and the local directory you want to use (example below) then hit Clone.

![](https://i.imgur.com/HnuLgoP.png)

That’s it!  You now have a local version of the SCED code repository.

## Configure Atom
Next we need to set up Atom’s TTS integration.  In Atom, select the menu File...Settings and then the Packages tab.  Locate the TTS plugin, and select Settings there.

![](https://i.imgur.com/SEvVyh7.png)

Locate the “Base Path for files…” entry, and set it to the local directory you used for the repository.  Make sure **#include other files** and **require() other files** are checked.

![](https://i.imgur.com/oF2wBAp.png)

## Start Tabletop Simulator and load an SCED save game
The GitHub integration was introduced in SCED 2.3.  Ensure you are using an updated version of the save.  Then press **Ctrl+Shift+L** to retrieve the scripts from the running TTS game.

## Working In the Mod and Making Changes
This is a high level overview of the basic workflow for adding code to the mod and repository.  There are a number of guides out there for working with Atom, TTS, and GitHub which can provide addition details, or feel free to ask for help in the #contribution-creators-discuss channel on Discord.

1. Load the mod and retrieve the scripts in Atom (described above)
2. Create a new branch to work in.  At the bottom right of Atom click on the Branch indicator (it likely says main), and create a new branch \

![](https://i.imgur.com/d8PTgl2.png)

1. Make code changes and push them to TTS using **Ctrl+Shift+S**. There are some oddities in how TTS handles saving.  Saving to the mod from Atom will revert to the last loaded save before updating the code.  You’ll also need to save the TTS game to get your changes into the new save.  Despite the “Save and Play” naming, it **does not** actually save the mod.
2. When you’re happy with your changes, Commit them.  On the Git tab (**Ctrl+Shift+9**) you’ll see your changes in the top list.  Select and stage the ones you want by right-clicking, and selecting Stage.  You can stage multiple files in one change.  Then enter a commit message describing your change, and press the **Commit to &lt;branch> **button.
3. In the bottom right of Atom the “Fetch” button should now read “Publish” or “Push”.  Press this to upload your changes to GitHub.
4. Submit a pull request to move your branch changes into the main branch.  This is most easily done on the GitHub website.  **TODO: Add detailed instructions**
5. If you’re adding new code that requires an object in TTS, contact the mod manager (FinnTheBootlegger) about adding it.

And that’s it! (I know, right?)  If you’re new to coding and source control we fully appreciate that this may be overwhelming, but we’re here to help.  Feel free to ask in Discord if you need help setting things up or want to collaborate on a project.

## But Where’s the Code? A Quick Primer on require()
If you’ve worked in TTS and Atom before, you’re probably accustomed to selecting an object and seeing the scripts on it.  In older versions of SCED you’d see something like this:

![](https://i.imgur.com/Z7W0CVA.png)

But when you select an object in SCED, for most of them you’ll see something like this:

![](https://i.imgur.com/IxEA1lO.png)

So where’s the code?  This is the magic of the `require()` statement.  This tells Atom to include the contents of another file when you save the object to TTS.  This makes the object script (which can be clobbered or easily lost in TTS) minimal, while the real code is safely stored locally.  It also enables multiple objects to easily share the same script, so that changing one updates them all.
