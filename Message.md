<h1>Message</h1>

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
		<th>string</th>
		<th>content</th>
		<th>Content of the message</th>
	</tr>
	<tr>
		<th>string</th>
		<th>content</th>
		<th>Content of the message</th>
	</tr>
	<tr>
		<th>long</th>
		<th>ID</th>
		<th>ID of the message</th>
	</tr>
	<tr>
		<th>long</th>
		<th>channelID</th>
		<th>Channel ID of the message</th>
	</tr>
	<tr>
		<th>long</th>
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
		<th>string</th>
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
		<th>string</th>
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
		<th>long</th>
		<th>channelID</th>
		<th>The Channel ID of the message you want to edit</th>
	</tr>
	<tr>
		<th>long</th>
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
		<th>long</th>
		<th>channelID</th>
		<th>The Channel ID of the message you want to edit</th>
	</tr>
	<tr>
		<th>long</th>
		<th>ID</th>
		<th>The ID of the message you want to edit</th>
	</tr>
	<tr>
		<th>DiscordEmbed</th>
		<th>embed</th>
		<th>The embed you'd like to add/change</th>
	</tr>
</table>