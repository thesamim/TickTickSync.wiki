# Notices of Notable Changes

<br>
<hr>
<h2 id='priorTo1.0.36'>Changes prior to 1.0.36 -- New Task Limiting rules</h2>
<p>Tasks tagged with <strong>#ticktick</strong> will always be uploaded to TickTick. 
Tasks updated in Obsidian will always be updated to TickTick. Sychronization from TickTick 
applies to all Tasks, <u>unless</u> a limiting <b>Project</b> or a limiting <b>Tag</b> are set in Settings.</p>
<p>You can choose a limiting <strong>Project</strong> and/or a limiting <strong>Tag</strong>.</p>
<p>Given a project <b>LimitProject</b> and a Tag <b>LimitTag</b>, the synchronization rules are:</p>
<table border="1">
<tbody>
<tr>
<th>Project</th>
<th>Tag</th>
<th>AND/OR</th>
<th>Result</th>
</tr>
<tr>
<td>LimitProject</td>
<td>N/A</td>
<td>N/A</td>
<td>Only the Tasks in LimitProject will be synched bi-directionally</td>
</tr>
<tr>
<td>N/A</td>
<td>LimitTag</td>
<td>N/A</td>
<td>Only the Tasks with the LimitTag tag will be synched bi-directionally</td>
</tr>
<tr>
<td>LimitProject</td>
<td>LimitTag</td>
<td>AND</td>
<td>Only the Tasks that are both in the LimitProject and have the LimitTag tag will be bi-directionally synched</td>
</tr>
<tr>
<td>LimitProject</td>
<td>LimitTag</td>
<td>OR</td>
<td>All the Tasks in LimitProject and All the Tasks with the LimitTag tag will be bi-directionally sycnhed.</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p> 

<br>
<hr>
<h2 id='priorTo1.0.40'>Changes from 1.0.36 to 1.0.40 -- New Date/Time Handling</h2>
<h3>Dates and Times are now respected</h3>
<p>⚠️<strong>NB: Old date formats will be converted on the next synchronization operation.</strong>⚠️</p>
<p>⚠️<strong>NB: TickTickSync still doesn't handle the Tasks Plugin recurrence and task dependency data elements. If this is a big enough issue for enough people, I will add that functionality.</strong>⚠️</p>
<p>1.0.40 introduces proper handling of dates. In this release, Start/Scheduled date, Due date, Creation Date, Completed Date, Cancelled Date are all treated as distinct dates and preserved across synchronizations. Additionally, Start/Scheduled date times and Due date times are now handled. </p>
<p><strong>Note:</strong> Regarding Start Date and Scheduled Date, TickTick only has Start Date. If you enter either a Start Date OR a Scheduled Date, it will be treated as a Start Date in TickTick. If you enter both a Start Date and a Scheduled Date the Start Date will be used for the TickTick Start Date. The Scheduled Date will be preserved, but not reflected in TickTick<p>
<p><strong>Dates and Times are not handled for Task Items. If this is a big deal for you, please open an issue.</strong></p>
<h3>Time representation.</h3>
Times associated with dates will be presented as follows:
<h4>Only one date has a time</h4>
<pre>- [ ] [hh:mm] task text #ticktick 📅 yyyy-mm-dd</pre>
<h4>Two dates (Start/Scheduled date and Due date) have a time</h4>
<pre>- [ ] [hh:mm - hh:mm] task text #ticktick 🛫 yyyy-mm-dd 📅 yyyy-mm-dd</pre>

To edit the time, you can either edit the times in the square brackets OR add new times after the date for which you want to alter the time. Please [See Examples below](https://github.com/thesamim/TickTickSync/wiki/Notable-Changes/#to-change-the-due-date-time).

<h3>Examples:</h3>
<h4>Task with Due Date, no Time</h4>
<p>If you type:<p>
<pre>- [ ] Task Entered with just a due date. 📅 2024-12-02 #ticktick</pre>
<p>After Synchronization it will become:</p>
<pre>- [ ] Task Entered with just a due date.  [link] #ticktick 📅 2024-12-02</pre>
<h4>Task with Due Date and Time</h4>
<p>If you type:<p>
<pre>- [ ] Task Entered with a due date and a time 📅 2024-12-02 10:00 #ticktick</pre>
<p>After Synchronization it will become:</p>
<pre>- [ ] [10:00] Task Entered with a due date and a time  [link] #ticktick 📅 2024-12-02</pre>
<h4>Task With Start/Scheduled Date and time, and Due Date and time</h4>
<p>If you type:<p>
<pre>- [ ] Task Entered with a start date and time, and a due date and time 🛫 2024-12-02 10:00 📅 2024-12-05 11:00 </pre>
<p>After Synchronization it will become:</p>
<pre>- [ ] [10:00 - 11:00]  Task Entered with a start date and time, and a due date and time  [link] #ticktick  📅 2024-12-05 🛫 2024-12-02</pre>
<h5>To Change the due date time</h5>
You can either now type:
<pre>- [ ] [10:00 - 17:00]  Task Entered with a start date and time, and a due date and time  [link] #ticktick  📅 2024-12-05 🛫 2024-12-02</pre></pre>
OR
<pre>- [ ] [10:00 - 11:00]  Task Entered with a start date and time, and a due date and time  [link] #ticktick  📅 2024-12-05 17:00 🛫 2024-12-02</pre>
In either case, after synchronization the task will become:
<pre>- [ ] [10:00 - 17:00]  Task Entered with a start date and time, and a due date and time  [link] #ticktick  📅 2024-12-05 🛫 2024-12-02 </pre>

<br>
<hr>
<h2 id='priorTo1.1.1'>Changes from 1.0.40 to 1.1.1 -- Note synchronization</h2>
<h3>Notes are now synchronized.</h3>
<p>TickTickSync will now synchronize Notes</p>
<p>Markdown is supported in TickTick. TickTick's implementation of Markdown is not exactly the same as Obsidian's. TickTickSync doesn't try to rationalize the differences. TickTickSync sends and receives the text as entered.<p>
<h3>Notes will look like this in the file (IDs and links removed for clarity):</h3>

```
- [ ] Task with Just a Note
  -------------------------------------------------------------
  # A Note
  ## This is the sub-heading in the note.
  This is the content.
  -------------------------------------------------------------
```
```
- [ ] Task with Items and a Note
  -------------------------------------------------------------
  # With Items, the note looks slightly different
  Items follow this text.
  ------------------------------------------------------------- 
	- [ ] First Item  
	- [ ] Second Item 
```

<br>
<hr>
<h2 id='priorTo1.1.7'>Changes from 1.1.1 to 1.1.7 -- Note and Default Project Settings</h2>
<h3>Notes synchronization is now optional.</h3>
Notes are synchronized by default. To prevent synchronization, go to settings:<br><br>

![Note Synchronization Settings](https://github.com/user-attachments/assets/37a39562-d04d-46c4-87a0-8259e896b903)

<h3>Default Project settings fix.</h3>
To date, if a task was added to a file that did not have a default project association the task would be added correctly but an update to the Task from TickTick would cause the task to be added to Obsidian incorrectly. This is now fixed, additionally, the settings for default settings have been slightly clarified.<br><br>

![Default Project Settings.](https://github.com/user-attachments/assets/be7c02be-7e6f-4205-9f4e-5da954c965e4)

<br>
<hr>
<h2 id='priorTo1.1.8'>Changes from 1.1.7 to 1.1.8 -- Link to Tasks now Configurable</h2>
<h3>Link to Tasks in TickTick and Obsidian are now configurable</h3>
In settings:

![image](https://github.com/user-attachments/assets/c62f1777-3c41-4123-bbc3-4bc6c9ccdd69)
<br>
The options are:
<br>
![image](https://github.com/user-attachments/assets/ec621466-0f89-45f2-82a1-396caf27b716)
<br>
<h4>When syncing from TickTick to Obsidian</h4>
<ul>
<li><em>'No Link'</em>: Nothing will be added to the Task or to Notes </li>
<li><em>'Link in Task'</em>: A link to the Task in TickTick will be added to the task line. (This is the current behavior, and the default setting.)</li>
<li><em>'Link in Description'</em>: a link to the Task in TickTick will be added as the first line of the Task's Notes. NB: If Note Synchronization is disabled, this option is not available.</li>
</ul>
<h4>When syncing from Obsidian to TickTick</h4>
<ul>
<li><em>'No Link'</em>: Nothing will be added to the Task or to Notes</li>
<li><em>'Link in Task'</em>: A link to the Task in Obsidian will be added to the task line. (This is the current behavior, and the default setting.)</li>
<li><em>'Link in Description'</em>: a link to the Task in Obsidian will be added as the first line of the Task's Notes. NB: If Note Synchronization is disabled, this option is not available.</li>
</ul>

<br>
<hr>
<h2 id='priorTo1.1.9'>Changes from 1.1.9 to 1.1.10 -- Several Changes</h2>
<h3>Tasks created in a file will stay in that file.</h3>
When you create a file that is not associated with a folder/list, that task will stay in that file when updated from TickTick.<br>
eg: Task 123 is created in file foo.md. Task 123 is then updated from TickTick. The update will be applied to foo.md <br>
Prior to this release, updates from TickTick would move Task 123 to the default project file causing duplicate task issues.<br>
<br><b>NB: If you move Task 123 from one project/list to another, it will not be automatically moved in Obsidian. It will have to be moved manually.</b>
<h3>Tasks Backup settings have moved to Manual Operations, and you can now set a folder for the backup</h3>
You can chose to skip automatic backups, and you can set a folder for the backups:
<img width="770" height="405" alt="image" src="https://github.com/user-attachments/assets/d6b53b06-9d84-4684-870d-c66bc06f7c6d" />
<h3>Note separator is now configurable</h3>
You can now choose your own delimiter string, or no delimiter at all for Notes.

[Please see this suggestion for DataView compatability](https://github.com/blacksmithgu/obsidian-dataview/discussions/2604#discussioncomment-13584370)

<br>
<br>
<img width="778" height="559" alt="image" src="https://github.com/user-attachments/assets/91f86a7b-ec42-4cb3-a47f-ec190518eb53" />

<br>
<hr>
<h2 id='priorTo1.1.14'>Changes from 1.1.11 to 1.1.14 -- Can now login with SSO/2FA enabled account on Desktop</h2>
<h3>Desktop SSO/2FA login added.</h3>
On Desktop, if your account is set up with SSO (eg: you login with "youremail@gmail.com", and have not set up a password on TickTick ) or 2FA (Two Factor Authentication), you can now login using a Web Site login.<br><br>
If your account set up with a username and password, you can still login using Regular Login.<br><br>
Due to Mobile limitations, you can only login using Regular Login. However if your account is set up with SSO/2FA, you can login from desktop first, 	synchronize your vault your mobile device and you will be logged in.

<br>
<hr>
<h2 id='priorTo1.1.15'>Changes from 1.1.15 to 1.1.16 -- Note handling improvements.</h2>
<h3>Can now have checklist items and TickTick Task links in notes.</h3>

Enhanced Notes parsing to allow for checklists and linked tasks from TickTick.

Additional improvement: To start a new note, just start the line after the task description with two spaces. You don't have to type the delimiters (if you had them set up) anymore.



