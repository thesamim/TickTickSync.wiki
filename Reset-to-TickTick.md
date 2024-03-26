# CAUTION: deleting files from your vault is dangerous. Please be sure to the back everything up before doing anything to your vault.


## If you want to start over, and are feeling pretty brave :) :

1. Close Obsidian everywhere.
1. Back up the default project file.
1. Back up <your vault root>\.obsidian\plugins\tickticksync\data.json
1. edit <your vault root>\.obsidian\plugins\tickticksync\data.json
1. Find the "tasks": entry and make it "tasks": [] (ie: delete all the task entries)
1. Find the "fileMetadata": entry and make it "fileMetadata": {} (ie: delete all the fileMetaData entries)
1. Verify that the JSON parses correctly after changes (I suggest going to https://jsonlint.com and pasting the content there to validate it.)
1. delete the default project file
1. Restart Obsidian in one place
1. Sync again.

That should reset your default project file to look like your TickTick...