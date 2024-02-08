# TickTickSync Documentation
## Configuration

1.  Open Obsidian's `Settings` window
2.  Select the `Community plugins` tab on the left
3.  Under `Installed plugins`, click the gear icon next to the `TickTickSync` plugin
4. Click Login to get started. 


## Settings
### Access Control
1. TickTick/Dida: Choose your home server
2. Login: on changing the home server, or if you are notified to login:
   1. Click on the Login button
   2. In the browser window: Login to your home server
   3. Close the browser window

### Sync Control

1. Default folder location:  
    By default, TickTickSync saves files created to hold Ticktick tasks to the root folder ("/"). To choose an alternative directory, search for or type in the new folder name. 
2. Default project:  
    New tasks will be added to the default project, and you can change the default project in the settings.

#### Limit Synchronization
To limit the tasks TickTickSync will synchronize from TickTick to Obsidian you can select a tag or project(list). If a tag is entered, only tasks with that tag will be  synchronized. If a project(list) is selected, only tasks in that project will be synchronized. If  both are chosen only tasks with that tag in that project will be synchronized.")

When limiting Tag or limiting project are chosen, any Task created in Obsidian with the tag #TickTick in any folder will be added to TickTick. the task can only be updated from Obsidian.

Examples:


| Limiting Tag | Limiting Project |   Task Tagged with | Task Location | Result |
|--------------|------------------|--------------------|---------------|--------|
|              |                  |#ticktick|N/A|Tasks can be updated from Obsidian or TickTick|
|              |                  |||||
| #onlySync    |               |#ticktick|N/A|Task can only be updated from Obsidian. |
| #onlySync    |               |#ticktick #onlySync |N/A|Task can be updated from Obsidian and TickTick|
|              |                  |||||
|              | ThisListOnly     |#ticktick |File who's default project is ThisListOnly|Task can be updated from Obsidian and TickTick|
|              | ThisListOnly     |#ticktick | Any other file |Task can only be updated from Obsidian. |
|              |                  |||||
| #onlySync    | ThisListOnly     |#ticktick #onlySync|File that has default project of ThisListOnly|Task can be updated from Obsidian and TickTick|
| #onlySync    | ThisListOnly     |#ticktick|Any other file|Task can only be updated from Obsidian. |
| #onlySync    | ThisListOnly     |#ticktick #onlySync| Any other file |Task can only be updated from Obsidian. |

1. Project:   
    The Project/List containing tasks in order to be synchronized
2. Tag:  
    The tag tasks must have in order to be synchronized. 
3. Automatic synchronization interval time:   
    The time interval for automatic synchronization is set to 300 seconds by default, which means it runs every 5 minutes. You can modify it yourself.

4. Full vault sync  
    By enabling this option, the plugin will automatically add `#ticktick` to all tasks, which will modify all files in the vault. **NOTE: This includes all tasks that are currently Items of a task.**

### Manual Operations
#### Manual Sync
Click "Sync" button to force syncrhronization
#### Check Database
Click "Check Database" to check for possible synchronization errors. 
#### Debug Mode
Turn on for additional debug logging. Useful for troubleshooting.
#### Backup TickTick Data
Click "Backup" to backup TickTick data, The backed-up files will be stored in the root directory of the Obsidian vault as CSV files compatible with TickTick's "Import Backup".

**Note**: TickTick limits backups to 4 backups a day through the APO. Please use judiciously.
## Usage

### Task format

Please see [Task Examples](#task-examples)

| Syntax                                                                  | Description                                                                                                                                                                                                                                                                                                                                                                                                           | Example                                         |
| ----------------------------------------------------------------------- |-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------| ----------------------------------------------- |
| #ticktick                                                               | Tasks marked with #ticktick will be synced to TickTick. Tasks without the #ticktick tag, but are one line below a #ticktick task and indented will be treated as Task Items (See Example Below). If you have enabled Full vault sync in the settings, #ticktick will be added automatically to **ALL** Tasks. UnTagged Tasks are ignored. Please see [Task Examples](#task-examples)                                  | `- [ ] task #ticktick`                          |
| 📅YYYY-MM-DD | The date format is 📅YYYY-MM-DD, indicating the due date of a task.                                                                                                                                                                                                                                                                                                                                                   | `- [ ] task content 📅2025-02-05 #ticktick`   <br>Supports the following calendar emojis.📅📆🗓🗓️|                                                                                                                                                                                                                                                                                                                  | `- [ ] task content 📅2025-02-05 #ticktick`     |
| #projectTag | New tasks will be added to the default project(For example, inbox .), and you can change the default project in the settings or use a tag with the same name to specify a particular project.                                                                                                                                                                                                                         | `- [ ] taskA #ticktick` will be added to inbox.<br>`- [ ] taskB #tag #testProject #ticktick` will be added to testProject.|
| #tag                                                                    | Note that all tags without a project of the same name are treated as normal tags                                                                                                                                                                                                                                                                                                                                      | `- [ ] task #tagA #tagB #tagC #ticktick`        |
| Priority  | <p>TickTick only has three priority levels. They are mapped as follows.</p><table><thead><tr><th>TickTick</th><th>Obsidian</th></tr></thead><tbody><tr><td>0</td><td>null</td></tr><tr><td>0</td><td>&#39;⏬&#39;</td></tr><tr><td>1</td><td>&#39;🔽&#39;</td></tr><tr><td>3</td><td>&#39;🔼&#39;</td></tr><tr><td>5</td><td>&#39;⏫&#39;</td></tr><tr><td>5</td><td>&#39;🔺&#39;</td></tr></tbody></table>  | `- [ ] task ⏫ #ticktick` |

### Task examples
<table>
<tr>
<th> Task with Sub Tasks </th>
<th> Task with Items </th>
<th> Task ignored</th>
</tr>
<tr>
<td>

- [ ] Task with Sub Tasks #ticktick
	- [ ] Sub Task 1 #ticktick
	- [ ] Sub Task 2 #ticktick

</td>
<td>

- [ ] Task with Items #ticktick
	- [ ] Item 1
	- [ ] Item 2

</td>
<td>


- [ ] This task will be ignored. It does not have a ticktick tag.


</td>
</tr>
</table>


### Set a default project for each file separately

The default project in the setting applies to all files. You can set a separate default project for each file using command.

![Set Default Project](https://github.com/thesamim/TickTickSync/blob/master/attachment/command-set-default-project-for-file.png)
![Set Default Project Modal](https://github.com/thesamim/TickTickSync/blob/master//attachment/default-project-for-file-modal.png)

You can see the current file's default project in the status bar at the bottom right corner.  

![Status Bar](https://github.com/thesamim/TickTickSync/blob/master/attachment/statusBar.png)

### Moving Tasks

#### Moving a Task in TickTick:

Drag and drop the task between projects.

* If the target project is a project which is [assigned to a default file](https://github.com/thesamim/TickTickSync/wiki/Documentation#set-a-default-project-for-each-file-separately) the Task will end up in that file in your vault.
* If the target project is a project that is not [assigned to a default file](https://github.com/thesamim/TickTickSync/wiki/Documentation#set-a-default-project-for-each-file-separately) the Task will end up in the assigned default file.

#### Moving a Task in Obsidian:

Cut and Paste the task between files.

* If the target file has a default project, the task will be moved to the same project in TickTick
* If the target file does not have a default project, the task will be moved to the designated default project in TickTick
* If the target file does not have a default project, and not default project for TickTickSync is assigned, the task will be moved to the Inbox in TickTick

### Changing Task hierarchy

All Task hierarchy changes are reflected after a synchronization cycle.





# Warnings and Cautions
## Inbox Task Handling

If you set a default folder in TickTickSync, and it is NOT the Inbox, and you do not have a default file for the Inbox, tasks created in the Inbox will be moved to the default folder and file.

## New date handling
:warning:

CAUTION!
Issues [16](https://github.com/thesamim/TickTickSync/issues/16) and [31](https://github.com/thesamim/TickTickSync/issues/31) referring to the inability to use the Tasks plugin query functionality have been resolved. BUT the Tasks plugin does not handle time in due date.

Please see the following issues in Tasks for details:

https://github.com/obsidian-tasks-group/obsidian-tasks/issues/1505
https://github.com/obsidian-tasks-group/obsidian-tasks/issues/2444
https://github.com/obsidian-tasks-group/obsidian-tasks/issues/1505
As of now:

If you add a time element to a due date (eg: 📅 2024-01-25 15:00) from Obsidian, the due date and time will be set correctly in TickTick, but they will be stripped from Obsidian on task add.
If you add a due date with a time element from TickTick, it will not appear in Obsidian. But the task will still have the time set correctly.
If you then update that task, the time should be preserved. I say should because I have not tested all timezone difference variants.
If you wish existing tasks to be query compatible, update them from TickTick. When they are synced back in, they will be in the correct format.
If this is not desirable behavior: Please let me know and I can make this a setting (eg: "Time is important to me, Task Queries aren't", "Time is not important to me, Task queries are") to determine the TickTickSync behavior.

Of course, if Tasks is updated to deal with this issue, TickTickSync will be updated to not mess with the time element anymore.

:warning: