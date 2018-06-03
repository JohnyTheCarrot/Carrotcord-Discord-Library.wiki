<h3>Bot (constructor)</h3>
<table>
	<tr>
		<th>Type</th>
		<th>Property</th>
		<th>Description</th>
	</tr>
	<tr>
		<td><a href="https://msdn.microsoft.com/en-us/library/system.string%28v=vs.110%29.aspx">string</a></td>
		<td>token</td>
		<td>Your bot's token</td>
	</tr>
</table>

<h3>Usage</h3>
<pre><code>
	class Program
	{

		public static void Main(string[] args)
			=> new Program().MainAsync().GetAwaiter().GetResult();
			
		public static Bot bot;
		private string token = "INSERT TOKEN HERE";
		
		public async Task MainAsync()
		{
			bot = new Bot(token);
			await Task.Delay(-1);
		}

	}
</code></pre>