# Wordsify

Wordsify keeps the YouTube and TikTok videos you save, with their full transcripts, in one library. This plugin connects Claude to your library and adds four skills, so you can ask about anything you saved: find the passage where something was said, compare several videos, or turn one into notes, flashcards or a post. You don't watch the video again: you ask for what you needed from it.

## Skills

- **ask-my-videos**: answers from your library, naming each video's title and linking to the moment it says it.
- **study-notes**: lecture notes and flashcards in the Wordsify app's own formats, saved with the video.
- **repurpose**: a LinkedIn post, a blog post, a thread for X, a newsletter or a script breakdown from a video you saved.
- **daily-brief**: for a schedule, what you saved since yesterday, briefly.

What you make is saved with the video, and shows in the Wordsify app on your phone and in the browser extension for Chrome, Edge, Firefox and Safari. Claude can use any of the app's 27 AI tools, including translation into 41 languages.

## Use it

1. Add the plugin, then connect Wordsify under **Connectors** on the plugin's page and sign in with Apple or Google: the account you use in the Wordsify app, or a new one.
2. Ask: "What have I saved this week?", or "Make flashcards from the last lecture I saved, and save them with it."
3. To add a video, give its YouTube or TikTok link and ask for something from it. You can also share a video to the Wordsify app on your phone, or save it with the browser extension.

## What it runs and sends

The plugin holds instructions only: nothing runs on your computer. Its connector is Wordsify's MCP server, https://mcp.wordsify.io/mcp. When Claude uses one of its tools, it searches and reads the transcripts and saved outputs in your Wordsify library, saves a video when you give its link, and saves what Claude wrote with a video. It can't delete a video, and it replaces something saved only when you ask. What Claude reads from your library goes to Anthropic, under its terms. Disconnect at any time in the Wordsify app (Settings, then ChatGPT and Claude) or in Claude.

- Privacy policy: https://wordsify.io/privacy
- Terms: https://wordsify.io/terms
- Support: https://wordsify.io/support

Wordsify isn't affiliated with YouTube or TikTok.

## License

Proprietary, all rights reserved. See [LICENSE](LICENSE).
