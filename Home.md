So I have written a few adult games for Quest 5, and had kind of cheated by not having a command line, or very much restricting what the player can actually do. What I had always hoped to do is a parser game when the player can do _anything_. So I started to write a library to handle that, and then I heard about Quest 6. It has some big advantages, as described [here](https://github.com/ThePix/QuestJS/wiki), and the only down side really is no editor. And  as I was writing a library, I was not using an editor anyway.

So this is my QuestX library, a bunch of extensions to Quest 6 supporting adult games.

This will NOT include a whole bunch of lurid sex scenes - that is for the author to write. What it does is give an infrastructure, making it easy for an author to create rather than code.

### Installing

First get Quest 6, from here: https://github.com/ThePix/QuestJS

You should put it in its own folder (directory), call it whatever you want.

Download the QuestX files to your computer. There are two folders, plus a file, page-x.html; it all needs to get into that new folder you just created. So now if you look in that folder you should see a whole load of sub-folders including "libx" and "game-x" from QuestX; and "game", "lang" and "lib" from Quest 6, as well as a couple of files.

Double click on "page.html" and you will see the Quest 6 base game in your browser (nothing from QuestX yet). Press F12 on your keyboard to see the console (you may also need to select the console tab) and check it is not complaining that it cannot find a file. If it cannot it, this is an issue with Quest 6, take it up with them!

If you now double click on "page-x.html" you will see an example game (really just a place for me to test stuff, so don't expect a plot or anything!). Press F12 again to see the console and check it is not complaining that it cannot find a file.

### Create a game

To create you own game, you will be editing the files in the "game" folder, as they are basically a blank slate for you. The first thing to do is add a line to the settings.js, which have Quest load the library files.

```
settings.customLibraries.push({folder:'libx', files:[
  "setupX", "responsesX", "npcX", "templatesX", "commandsX",
  "worldX", "madeof", "wearableX", "wardrobe", "generator", "lists"
]})
```

Now go into "game/data.js" and create your game. I suggest you start with [here](https://github.com/BlueSkinkFiction/QuestX/wiki/NPCs-and-the-Player) for creating your NPCs and the player too, as you have to use the ACTOR template. Note that furniture and clothing also must be created in the QuestX way.


