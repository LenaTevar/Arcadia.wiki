
## aka wtf I'm doing

* Welp, Gradle doesn't even want to build the project

Check your java. Maybe you have java 32 bits installed, maybe the path is not correct. Check the path and JAVA_HOME directs to java x64 and do the thing `./gradlew setupDecompWorkspace eclipse`
* And now what?

Read a lot and watch a lot of tutorials. Plan your folders. 
* My information doesn't show in Minecraft -> Mods, actually there is some stuff that doesn't show properly

Are you running through eclipse? don't do that if you don't need it. Try running through power shell/cmd ./gradle runClient
* I have my first item/block but the texture is not showing. 

DO **NOT** USE CAPITAL LETTERS IN RESOURCES and if it's not working after changing that, then check the error in console and probably there is some problem with the folders. Just in case check that you are not messing with blockstates and models. If you are not used to JSON, all JSON looks the same. 
* The name of the item/block is not showing. 

That's languages problem. 
Try using lower case in the title "en_us.lang". 
Check that item.YOURSTUFF.name=stuff is actually an item and not a block or whatever. 
Check that is no blank spaces between item.NOBLANKSPACESHERE.name=But is ok here

* My recipe is not working!

Try this: 
  * The Json is not correct. Try one of the thousand spellcheckers for json online.
  * The folder is not named correctly. Remember, lower cases and shit.
  * When you find your ideal json, save a template. 

