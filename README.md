# Build new audio experiences on Zeno

Turn a podcast into a radio station. Launch a podcast network. Give your app its own live channel. Zeno runs the audio infrastructure underneath: streaming, AutoDJ, podcast hosting, RSS feeds, transcripts and listener stats. You build the experience on top.

These open source apps show what's possible. Try them, fork them, or connect the [Zeno MCP](https://podcast-mcp.zenomedia.com/developers/quickstart/?utm_source=github&utm_medium=readme&utm_campaign=zeno-mcp-examples) and build your own with your AI assistant.

## Apps you can try and fork

| Podcast to Radio | Retro Podcasts | Team Talk |
| --- | --- | --- |
| [![Podcast to Radio home page](https://raw.githubusercontent.com/zeno-media/zeno-podcast-to-radio/main/docs/images/home.png)](https://zeno-retro-radio.netlify.app) | [![Retro Podcasts home page](https://raw.githubusercontent.com/zeno-media/zeno-retro-podcasts/main/docs/images/home.png)](https://zeno-retro-podcasts.netlify.app) | [![Team Talk home page](https://raw.githubusercontent.com/zeno-media/zeno-team-talk/main/docs/images/home.jpg)](https://zeno-team-talk.netlify.app) |
| Turn any podcast into a 24/7 radio station that shuffles its episodes | Launch your own podcast platform, with creators, uploads, RSS feeds and listener stats | Pick your sports teams and get a five-minute podcast about them from two AI hosts |
| [**Try it live**](https://zeno-retro-radio.netlify.app) · [Code](https://github.com/zeno-media/zeno-podcast-to-radio) | [**Try it live**](https://zeno-retro-podcasts.netlify.app) · [Code](https://github.com/zeno-media/zeno-retro-podcasts) | [**Try it live**](https://zeno-team-talk.netlify.app) · [Code](https://github.com/zeno-media/zeno-team-talk) |

## What will you build?

A few ideas to start from:

- **A live show that becomes a podcast.** Record a station's stream on a schedule and publish each show as an episode.
- **An archive you can search.** Use episode transcripts to let listeners find the moment a topic came up.
- **A station for a place or a community.** Give a town, school, team or brand its own station, with a player on its website.
- **An AI-hosted station.** Bring your own voice model to make the segments, and let Zeno stream them around the clock.

Built something? [Open an issue](https://github.com/zeno-media/zeno-mcp-examples/issues/new) and show us.

## Connect the Zeno MCP

The server address is:

```
https://podcast-mcp.zenomedia.com/mcp
```

**Claude Code**

```bash
claude mcp add --transport http --callback-port 39152 zeno https://podcast-mcp.zenomedia.com/mcp
```

Then run `/mcp` inside Claude Code to sign in. Keep the `--callback-port` value: sign-in only accepts that port.

**Other assistants:** add the address above as a remote MCP server (sometimes called a custom connector) and sign in when asked.

You can start in a sandbox project. It's free, needs no card, and includes one radio station and up to 3 podcasts. See [pricing](https://podcast-mcp.zenomedia.com/developers/pricing/?utm_source=github&utm_medium=readme&utm_campaign=zeno-mcp-examples).

## Try a prompt

No code needed. Once connected, ask your assistant:

> Create a radio station called "Late Night Vinyl", then give me a link to upload my tracks and a player I can put on my website.

> Create a podcast called "Kitchen Stories" and give me its RSS feed.

> Show me how many people listened to my station this week, and from which countries.

## Run the example apps

Each app stands alone, with its own repo and its own Supabase project. Set up any of them:

- [Set up Podcast to Radio](https://github.com/zeno-media/zeno-podcast-to-radio#run-it)
- [Set up Retro Podcasts](https://github.com/zeno-media/zeno-retro-podcasts#setup)
- [Set up Team Talk](https://github.com/zeno-media/zeno-team-talk#run-it)

You need Node.js 22, a [Supabase](https://supabase.com) project for each app, the Supabase CLI, and a [Zeno API key](https://podcast-mcp.zenomedia.com/api-key?utm_source=github&utm_medium=readme&utm_campaign=zeno-mcp-examples). Team Talk also needs OpenAI and ElevenLabs API keys, which cost money for each episode; its Zeno key is optional, for podcast feeds.

They work well together too: paste the RSS feed of a Retro Podcasts show into Podcast to Radio to put it on the air.

### MCP or API?

- **While building**, your assistant uses the **MCP** to create and inspect stations and podcasts.
- **While running**, Podcast to Radio and Retro Podcasts call the **Zeno REST API** with a server-side key. Team Talk calls the **MCP** itself, also with a server-side key.

Both work with the same Zeno projects. See the [developer docs](https://podcast-mcp.zenomedia.com/developers/?utm_source=github&utm_medium=readme&utm_campaign=zeno-mcp-examples).

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
