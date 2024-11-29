# Notices of Notable Changes

<h2 id='priorTo1.0.36'>Changes prior to 1.0.36 -- There are new Task Limiting rules</h2>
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

<h2 id='priorTo1.0.40'>Changes from 1.0.36 to 1.0.40 -- New Date/Time Handling</h2>
<h3>Dates and Times are now respected</h3>
<p>1.0.40 introduces proper handling of dates. In this release, Start/Scheduled date, Due date, Creation Date, Completed Date, Cancelled Date are all treated as distinct dates and preserved across synchronizations. Additionally, Start/Scheduled date times and Due date times are now handled. </p>
<p><strong>Note:</strong> Regarding Start Date and Scheduled Date, TickTick only has Start Date. If you enter either a Start Date OR a Scheduled Date, it will be treated as a Start Date in TickTick. If you enter both a Start Date and a Scheduled Date the Start Date will be used for the TickTick Start Date. The Scheduled Date will be preserved, but not reflected in TickTick<p>
<h3>Examples:</h3>
<h4>Task with Due Date, no Time</h4>
<p>If you type:<p>
<pre>- [ ] Task Entered with just a due date. 📅 2024-12-02 #ticktick</pre>
<p>After Synchronization it will become:</p>
<pre>- [ ] Task Entered with just a due date.  [link] #ticktick 📅 2024-12-02
