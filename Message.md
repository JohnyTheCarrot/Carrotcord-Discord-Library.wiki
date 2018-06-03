<h2>Properties</h2>
<table>
	<tr>
		<th>Type</th>
		<th>Property</th>
		<th>Description</th>
	</tr>
	<tr>
		<th>User</th>
		<th>author</th>
		<th>Author of the message</th>
	</tr>
	<tr>
		<th><a href="https://msdn.microsoft.com/en-us/library/system.string%28v=vs.110%29.aspx">string</a></th>
		<th>content</th>
		<th>Content of the message</th>
	</tr>
	<tr>
		<th><a href="https://msdn.microsoft.com/en-us/library/system.string%28v=vs.110%29.aspx">string</a></th>
		<th>content</th>
		<th>Content of the message</th>
	</tr>
	<tr>
		<th><a href="https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/long">long</a></th>
		<th>ID</th>
		<th>ID of the message</th>
	</tr>
	<tr>
		<th><a href="https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/long">long</a></th>
		<th>channelID</th>
		<th>Channel ID of the message</th>
	</tr>
	<tr>
		<th><a href="https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/long">long</a></th>
		<th>guildID</th>
		<th>Guild ID of the message</th>
	</tr>
	<tr>
		<th>Guild</th>
		<th>Guild</th>
		<th>Guild in which the message was sent</th>
	</tr>
</table>

<h2>Instance Methods</h2>
<h3>rickroll</h3>
<p>
	Replies with a message starting with the link to Rick Astley's Never Gonna Give You Up and continues with your custom message.
</p>
<table>
	<tr>
		<th>Type</th>
		<th>Property</th>
		<th>Description</th>
	</tr>
	<tr>
		<th><a href="https://msdn.microsoft.com/en-us/library/system.string%28v=vs.110%29.aspx">string</a></th>
		<th>message</th>
		<th>The text to continue the message with</th>
	</tr>
</table>
<h3>delete</h3>
<p>
	Deletes the message
</p>
<h3>edit</h3>
<p>
	Edits the message
</p>
<table>
	<tr>
		<th>Type</th>
		<th>Property</th>
		<th>Description</th>
	</tr>
	<tr>
		<th><a href="https://msdn.microsoft.com/en-us/library/system.string%28v=vs.110%29.aspx">string</a></th>
		<th>content</th>
		<th>The new content</th>
	</tr>
</table>
<h3>edit</h3>
<p>
	Edits the message and adds/updates an embed
</p>
<table>
	<tr>
		<th>Type</th>
		<th>Property</th>
		<th>Description</th>
	</tr>
	<tr>
		<th><a href="https://msdn.microsoft.com/en-us/library/system.string%28v=vs.110%29.aspx">string</a></th>
		<th>content</th>
		<th>The new content</th>
	</tr>
	<tr>
		<th>DiscordEmbed</th>
		<th>embed</th>
		<th>The embed to update/add</th>
	</tr>
</table>
<h3>deleteReaction</h3>
<p>
	Removes a reaction from a message
</p>
<h3>deleteAllReactions</h3>
<p>
	Deletes all reactions from a message
</p>
<h3>addReaction</h3>
<p>
	Adds a reaction to the message.
</p>
<table>
	<tr>
		<th>Type</th>
		<th>Property</th>
		<th>Description</th>
	</tr>
	<tr>
		<th>Emote</th>
		<th>emote</th>
		<th>The emote to add</th>
	</tr>
</table>
<h3>deleteReaction</h3>
<p>
	Removes a reaction from a message
</p>
<table>
	<tr>
		<th>Type</th>
		<th>Property</th>
		<th>Description</th>
	</tr>
	<tr>
		<th>Emote</th>
		<th>emote</th>
		<th>The emote to remove</th>
	</tr>
	<tr>
		<th>User</th>
		<th>user</th>
		<th>The reaction's author</th>
	</tr>
</table>
<h3>reply</h3>
<p>
	This will post a message in the same channel of the original message.
</p>
<table>
	<tr>
		<th>Type</th>
		<th>Property</th>
		<th>Description</th>
	</tr>
	<tr>
		<th><a href="https://msdn.microsoft.com/en-us/library/system.string%28v=vs.110%29.aspx">string</a></th>
		<th>message</th>
		<th>The message to reply</th>
	</tr>
</table>
<h3>reply</h3>
<p>
	This will post a message in the same channel of the original message.
</p>
<table>
	<tr>
		<th>Type</th>
		<th>Property</th>
		<th>Description</th>
	</tr>
	<tr>
		<th><a href="https://msdn.microsoft.com/en-us/library/system.string%28v=vs.110%29.aspx">string</a></th>
		<th>message</th>
		<th>The message to reply</th>
	</tr>
	<tr>
		<th>DiscordEmbed</th>
		<th>embed</th>
		<th>The embed to attach to the message.</th>
	</tr>
</table>
<h2>Static Methods</h2>
<h3>edit</h3>
<p>
	This will post a message in the same channel of the original message.
</p>
<table>
	<tr>
		<th>Type</th>
		<th>Property</th>
		<th>Description</th>
	</tr>
	<tr>
		<th><a href="https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/long">long</a></th>
		<th>channelID</th>
		<th>The Channel ID of the message you want to edit</th>
	</tr>
	<tr>
		<th><a href="https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/long">long</a></th>
		<th>ID</th>
		<th>The ID of the message you want to edit</th>
	</tr>
</table>
<h3>edit</h3>
<p>
	This will post a message in the same channel of the original message.
</p>
<table>
	<tr>
		<th>Type</th>
		<th>Property</th>
		<th>Description</th>
	</tr>
	<tr>
		<th><a href="https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/long">long</a></th>
		<th>channelID</th>
		<th>The Channel ID of the message you want to edit</th>
	</tr>
	<tr>
		<th><a href="https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/long">long</a></th>
		<th>ID</th>
		<th>The ID of the message you want to edit</th>
	</tr>
	<tr>
		<th>DiscordEmbed</th>
		<th>embed</th>
		<th>The embed you'd like to add/change</th>
	</tr>
</table>