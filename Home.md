![Day Editor Loader](https://i.imgur.com/MqS5THz.png)

This is a loader mod for edits created in the DayZ Editor

Instructions:
1) Load the mod on your server, this will generated a folder called "EditorFiles" in your Server Profile directory
2) Drag your .dze files into this folder (you can find these in your profiles/Editor folder of your client when saving files)
3) Run server!

Spawning Loot: Add this line of code to the end if your init.c main function to Export Loot to your storage_1 folder
EditorLoaderModule.ExportLootData = true;

Important Note: Object deletion is a VOLATILE FEATURE - map changes, object changes, and game changes CAN break this tool. Prepare to keep your builds up to date with the latest version of DayZ

We are grateful to hear any feedback and suggestions from anyone, the best place to give it to us would be our [Discord](https://discord.gg/z65nVkU), please also join if you have any questions too!

(c) DayZ Editor 2020