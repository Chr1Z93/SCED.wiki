# A Primer on TTS Mod Decomposition
This aims to explain the basic concepts of mod decomposition - how and why to do it.

# Why Decomposition?
The SCED module is very large.  Including the dynamic download elements it’s nearly a million lines of JSON code.  Managing such a large mod is cumbersome and difficult to coordinate.  Contributors must either pass a working copy of the mod around, send individual saved objects, or just cut-and-paste code snippets.  As the mod continues to grow, this burden will continue to increase.  The solution to this is placing the mod in a source control repository (GitHub), but managing a single file hundreds of thousands of lines long is unrealistic, so we look to decomposition.

Decomposition is a simple idea: Split the large SCED mod into smaller chunks so each can be managed and developed independently.  Much of the work on SCED already applies these concepts, though on a limited and manual scale.

## TTS Mod Structure Overview
To understand how we decompose a mod it’s necessary to have a high-level understanding of the pieces involved.  There are three levels we’re concerned with:
* **Mod**: The entire SCED mod, all one million glorious lines of it.  It is essentially a large collection of objects.  This is the only thing TTS understands; while objects and code can be saved and passed around, they have little meaning on their own.
* **Object**: Every item in the mod is an object (well, almost).  Each card, token, playmat, and container is an object.  Each object holds information about its existence.  Location, size, images, orientation, scripting…  It’s all within the object.  There are no classes or templates in TTS - every instance of an object, even if they’re the same type of object, is independent.
* **Code**: Each object can have a script associated with it, as can the mod itself.  These scripts are in Lua and self-contained by the object.  This includes multiple copies of the same object, their scripts are unrelated.

Picking a few elements out of the mod, it looks like this:
![drawing](https://docs.google.com/drawings/d/12345/export/png)

This is not an easy system to work with.  Code is duplicated, and any changes must be applied to multiple copies of the object.  As an example, both the Playmat and ArkhamLoader objects need position information for the playmats (called Zones).  If someone makes a change to the positions on a Playmat object, they must send the details of that change to a single mod maintainer, who applies it five times, and needs to know that the Loader uses the same information.

A better system might look like this:
![drawing](https://docs.google.com/drawings/d/12345/export/png)

Code can be referenced from multiple objects, and common code can be shared between them.  If a Zone moves, it must only be changed once rather than five times.

This explains the benefit to code, but what about objects?  By decomposing the mod into its individual objects, each can be tracked and reviewed separately.  Changes to an object affect only that object, and not the rest of the code in the mod.  This makes the changes easy to see and review.

# How Does It Work?
There are two separate but unrelated steps: Decomposition and Integration.  Decomposition splits the elements apart; integration puts them back together into a form TTS can work with.  Each step, Mod → Object, and Object → Code requires a different approach.

## Mod → Object
Unfortunately there is no standard way to do this; it requires custom work.  Many mods do this, and each has their own approach.  We have two separate tools in development, and decomposing or integrating the mod will be as simple as running these tools.

Mod → Object decomposition splits the mod into (many) individual JSON files, each describing that object.  Each of these objects is then a separate file in source control.

Object → Mod integration takes all those separate elements and turns it back into a mod which can then be loaded and used in TTS.

The basic workflow will look like this:
1. Sync repository to a local copy
2. Integrate the sync’ed objects into a mod
3. Do whatever you’re going to do
4. Decompose the mod to separate objects
5. Push the changed objects to the repository

The change request to the repository will include only the objects that have changed.

## Object → Code
Fortunately, standard options for code decomposition do exist, though they require the use of specific coding environments.  Atom and VSCode both have plugins which can automatically decompose code.  The use of `require()` and `#include` statements create a dependency from one file of code to another, and the plugins automatically decompose and integrate the code as you work.  Code changes can be reviewed separately from object changes.

## Release Process
Currently, the process of generating a release is largely manual.  New components are sent to a mod maintainer, who then integrates them.  This is intensive, time consuming, error prone work.  If multiple contributors are adding changes to a single component, or a change affects multiple components, the effort increases dramatically.

With decomposition, releasing a new version of the mod is as simple as performing steps 1 and 2 in the workflow above.  Sync the repository, run the integration tool, and you have a mod which can be released.

# Why Doesn’t Everyone Do This?
Not every mod out there uses this approach, and SCED has gotten by pretty well in the past.  So what are the downsides?

First, this is undoubtedly a more complex process which distributes the effort and minimum knowledge to contribute to the mod.  Historically, contributors drop new toys in the channel then the maintainer periodically downloads them and manages the integration.  This places the burden on the maintainer, both in terms of knowledge and effort.  Automated decomposition requires every contributor to have a minimum working knowledge of GitHub and the ability to operate the decomposition/integration tools.  This can be mitigated with a hybrid approach where (e.g.) custom content creators could still send their creations to a maintainer for integration, but we should expect anyone making code or object changes to use the new system.

Second is simply the work involved, especially where the decomposition/integration tools are concerned.  These tools must be developed by us, and while work is already ongoing it is a nontrivial effort.

# Is It Worth It?
Yes.  Next question!

# No, Really… Is It Worth It?
Yes, really.  SCED continues to grow, and the load on the mod maintainer has continued to increase.  The difficulty of integration places severe limitations on the complexity of changes, or makes them very challenging.  As an example, a recent change in 2.3.0 required 32 new custom objects and changes to another existing one just for an incomplete implementation of the feature.  These were passed around to multiple people, with that process repeated each time a bug or issue was found.  Another changed almost 1,000 lines of code across 3 different files.

The benefits of this - source control with small easy reviews, history, simple releases that enable a beta channel and frequent updates, make the effort worth it.
