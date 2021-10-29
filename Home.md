![Day Editor Loader](https://cdn.discordapp.com/attachments/863178638216134676/903747150020747294/LoaderSpashPage.jpg)

This is a loader mod for edits created in the DayZ Editor

Steam Link to Mod [Dayz Editor Loader](https://steamcommunity.com/sharedfiles/filedetails/?id=2276010135)

Instructions:
1) Load the mod on your server, this will generated a folder called "EditorFiles" in your Server Profile directory
2) Drag your .dze files into this folder (you can find these in your profiles/Editor folder of your client when saving files)
3) Run server!

Spawning Loot:

Open your init.c with notepad ++ go down the page to right below `//INIT ECONOMY` section `(see example)`
![editor loader initc](https://cdn.discordapp.com/attachments/863178638216134676/886335897119911956/unknown.png)

Now that you have added that and saved the file, restart your server.

Go to `(storage_1)` inside the same mission folder, then `(export)` copy the mapgrouppos.xml it generates there .. replace it in your mission folder .. comment out //EditorLoaderModule.ExportLootData = true;

Save file .. restart server .. and loot will start spawning in the buildings you added.

`Important Note:` Object deletion is a VOLATILE FEATURE - map changes, object changes, and game changes CAN break this tool. Prepare to keep your builds up to date with the latest version of DayZ

We are grateful to hear any feedback and suggestions from anyone, the best place to give it to us would be our [Discord](https://discord.gg/z65nVkU), please also join if you have any questions too!

(c) DayZ Editor 2020