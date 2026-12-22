# Zeno MCP Examples

Open source apps built with the [Zeno MCP](https://podcast-mcp.zenomedia.com/). Zeno hosts radio stations and podcasts; the MCP lets your AI assistant create and manage them for you.

| Example | What it does |
| --- | --- |
| [**Podcast to Radio**](https://github.com/zeno-media/zeno-podcast-to-radio) | Turns a podcast or any RSS feed into a 24/7 radio station that shuffles its episodes |
| [**Retro Podcasts**](https://github.com/zeno-media/zeno-retro-podcasts) | Podcast hosting for multiple creators: uploads, publishing, RSS feeds and listener stats |

## Connect the Zeno MCP

The server address is:

```
https://podcast-mcp.zenomedia.com/mcp
```

**Claude Code**

```bash
claude mcp add --transport http zeno https://podcast-mcp.zenomedia.com/mcp
```

Then run `/mcp` inside Claude Code to sign in.

**Other assistants:** add the address above as a remote MCP server (sometimes called a custom connector) and sign in when asked.

You can start in a free sandbox project, which has usage limits.

## Try a prompt

No code needed. Once connected, ask your assistant:

> Create a radio station called "Late Night Vinyl", then give me a link to upload my tracks and a player I can put on my website.

> Create a podcast called "Kitchen Stories" and give me its RSS feed.

> Show me how many people listened to my station this week, and from which countries.

## Run the example apps

Each app has its own repo. They share one database and worker, so set them up in this order.

You need Node.js 22, a [Supabase](https://supabase.com) project, the Supabase CLI, and a [Zeno API key](https://podcast-mcp.zenomedia.com/api-key).

1. Set up [Retro Podcasts](https://github.com/zeno-media/zeno-retro-podcasts#setup). It holds the database and background worker for both apps.
2. Set up [Podcast to Radio](https://github.com/zeno-media/zeno-podcast-to-radio#run-it) with the same Supabase project and keys.

### MCP or API?

- **While building**, your assistant uses the **MCP** to create and inspect stations and podcasts.
- **While running**, these apps call the **Zeno REST API** with a server-side key.

Both work with the same Zeno projects. See the [developer docs](https://podcast-mcp.zenomedia.com/developers/).

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
