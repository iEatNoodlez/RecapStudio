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

- **Antigravity as a script writer.** A fifth card in Settings → Script writer runs Google's Antigravity command line, `agy`, on your Google AI plan instead of API credit: Gemini, or Claude (Opus and Sonnet) where your plan has it. Like Claude Code, an agent writes each chapter from the pictures, a few chapters at a time, and Suggest names, titles and translations use it too. Settings shows whether agy is signed in and how much of your plan's 5-hour limits is left, and **Sign in to Antigravity** opens its sign-in. Each agent may only read its request's files and use Recap Studio's tools: no commands, no writing files, no web. That's set for each run, so your own agy settings stay as they are.
- **Redraw the thumbnail with Antigravity.** Settings → Thumbnail redraw has Antigravity as a third service, with no key: agy's image tool (Nano Banana) repaints the thumbnail on your Google AI plan, in a couple of minutes.
- **Settings → Thumbnail redraw** no longer fails when it's opened in the first seconds after the app starts.
