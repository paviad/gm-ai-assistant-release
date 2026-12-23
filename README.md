# GM AI Assistant

A Foundry VTT module that puts your own Claude to work in your world. As GM, type
`/ai` and a request in chat:

> /ai make a journal entry for the dockside bar, with three regulars and a rumour each

> /ai build a scene from the map in my files, with walls and doors

> /ai roll attacks for the two guards against Mira

Only you see your request and the answer. The work is done by Claude Code, Anthropic's own
program, running on your computer under your own Claude account. There is no API key and no
server of ours in between.

[![Watch the demo video: a station map becomes a playable scene](docs/demo.jpg)](https://paviad.github.io/gm-ai-assistant-release/)

*Watch the demo (71 seconds, no sound). It shows a real run, sped up, with some chat text redrawn or shortened.*

This repository holds releases only; the code is inside each release.

## What you need

- Foundry VTT **version 14**
- A Windows PC or a Mac, and Chrome
- A Claude plan that includes [Claude Code](https://claude.com/claude-code). Requests count
  towards your plan's usage limits.

It was built and tested with Starfinder 2e. Other game systems are untested.

No other modules are needed. If your world uses
[SF2e Dual Classing](https://github.com/paviad/sf2e-dualclass-release), the assistant can also
build dual-class characters.

## Install

Whoever manages the Foundry server does this once. In Foundry's **Setup** screen, open
**Add-on Modules** → **Install Module**, paste this into *Manifest URL*, and click Install:

```
https://github.com/paviad/gm-ai-assistant-release/releases/latest/download/module.json
```

## Set up your computer

The GM does this once, on the computer they play on:

1. In the world, open **Game Settings** → **Manage Modules** and enable **GM AI Assistant**.
2. Open **Configure Settings** → **GM AI Assistant** → **Set up this computer**, and follow
   the steps. The window says when you are connected.

After that, start **Foundry with AI Assistant** when you want to use it, and keep its window
open. Each GM sets up their own computer with their own Claude account.

## What it can do

- Create, import and edit actors, items, journals, roll tables and scenes, including walls,
  doors, lights and tokens
- Read your documents, maps and pictures from the `GM AI Assistant Files` folder,
  which is in Documents on Windows and in your home folder on a Mac
- Help at the table: roll for NPCs, run the encounter, show handouts
- Look up rules in your compendiums, and search the web
- Keep campaign notes in your world, so later requests build on earlier ones
- Undo what it did for a request, with some exceptions such as scripts and uploaded files

## What to know first

- **Back up your world.** The assistant can make mistakes, and Foundry cannot bring back
  deleted documents.
- **What Claude reads is sent to Anthropic,** as with anything else you do in Claude. That
  includes the parts of your world and the files it needs for a request.
- **It cannot use the rest of your computer.** It sees one folder, `GM AI Assistant Files`,
  and any code folders you add. It cannot run programs.
- **It asks before running code.** If a request needs a script or macro, you see the code in
  Foundry and decide.
- **Nothing it makes is shown to players** unless you ask.

## Updates

Foundry's **Add-on Modules** list offers new versions. If the part on your computer then
needs updating too, a chat message tells you, and the same setup window does it.

To hear about new versions, click **Watch** → **Custom** → **Releases** on this page.

## Remove it

Uninstall the module in Foundry. On your computer, delete the `GM AI Assistant` folder, the
desktop shortcut, and `.gm-ai-assistant` in your home folder. `GM AI Assistant Files` holds
your own files, so check it before deleting it.

## Support

GM AI Assistant is free, and every feature stays free. If it has helped your game, you can
[buy me a coffee on Ko-fi](https://ko-fi.com/aviadpineles47076). Donations support my work on
the module; they don't pay for Claude, which you use on your own plan.

## License

Copyright © 2026 Aviad Pineles. Licensed under the
[GNU General Public License, version 3](LICENSE): you may use, change and share it, and
versions you share must be under the same license, with their source. It comes with no
warranty. The source code is in the release zip, including the part for your computer
(`computer-part.zip` inside it).

---

GM AI Assistant is not made or endorsed by Anthropic or Foundry Gaming LLC.
