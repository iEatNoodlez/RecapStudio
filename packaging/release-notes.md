**Which file?** Recap Studio comes in two editions, both free, for Windows and now for Linux. They keep the same projects and settings, and installing one over the other switches between them. Each copy updates to its own edition.

- **Recap Studio Lite**: the whole app, with no plugins. You can add single plugins in Settings → Manage plugins.
  - Windows: `Recap-Studio-Lite-{version}-setup.exe` (installs it) or `Recap-Studio-Lite-{version}-portable.zip`.
  - Linux: `Recap-Studio-Lite-{version}-x86_64.AppImage`.
- **Recap Studio Full Suite**: Lite with [Recap Studio's plugins](https://github.com/iEatNoodlez/RecapStudio-Plugins#readme) built in: finding the series, what's trending to make a project of, automation, posting to YouTube, branding, passing a site's Cloudflare check yourself in a window, more languages and file types.
  - Windows: `Recap-Studio-Full-Setup-{version}.exe` or `Recap-Studio-Full-Portable-{version}.zip`.
  - Linux: `Recap-Studio-Full-{version}-x86_64.AppImage`.

Copies on 0.1.x update to Lite. To move to Full Suite, install its setup over Lite once.

**On Linux:** an AppImage runs on Ubuntu 22.04, Debian 12, Fedora 36 or newer (64-bit). Make it executable (`chmod +x`, or Properties → Allow executing), then start it. [Linux](https://github.com/iEatNoodlez/RecapStudio/blob/main/docs/linux.md) in the docs covers where files go, fonts, video encoding and Ubuntu 24.04's sandbox.

## What's new

- **Grok as a script writer.** A sixth card in Settings → Script writer runs xAI's Grok Build command line, `grok`, on your Grok plan (SuperGrok or X Premium+) instead of API credit. Like Claude Code and Antigravity, an agent writes each chapter from the pictures, a few chapters at a time, and Suggest names, titles and translations use it too. Settings shows whether grok is signed in and lists your account's models, and **Sign in to Grok** opens its sign-in. Each agent may only read files and use Recap Studio's tools: no commands, no writing files, no web, no subagents, no memory. That's set for each run, so your own grok settings stay as they are, and the agents take nothing from your Claude Code or Cursor setup, which grok would otherwise read. It's the slowest of the three agent writers: about 19 minutes for the sample's chapter.
- **Fuller wording for sex scenes with Grok.** When Grok writes the script, scenes where everyone is a willing adult can be told more fully: each act and position as the pictures show it, anatomy in plain words and the climax as it's shown, still without porn slang. Forced or pressured scenes stay non-graphic, nothing sexual is written where anyone is under eighteen or a child is nearby, and a YouTube-safe project keeps its milder wording. The words are in the narration skill's `references/grok_wording.md`, to tune.
- **Redraw the thumbnail with Grok.** Settings → Thumbnail redraw has Grok as a fourth service, with no key: Grok Imagine repaints the thumbnail on your Grok plan, in a couple of minutes.
