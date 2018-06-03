<h1>Commands</h1>
<h2>Constructor</h2>
<table>
  <tr>
    <th>Property</th>
    <th>Description</th>
    <th>Required</th>
  </tr>
  <tr>
    <td>string name</td>
    <td>name of the command</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>List&lt;CommandRequirement&gt; requirements</td>
    <td>Conditions for the command like requiring the author of the command to be a certain person.</td>
    <td>No</td>
  </tr>
  <tr>
    <td>Action&lt;<a href="https://github.com/JohnyTheCarrot/Carrotcord-Discord-Library/wiki/CommandContext">CommandContext</a>&gt; context</td>
    <td>Action invoked when command is executed.</td>
    <td>Yes</td>
  </tr>


</table>
<pre>
<code>
new Command("name", new Action<CommandContext>(context => {
//code here
}));
</code>
</pre>


