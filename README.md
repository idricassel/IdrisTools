# Idri's Tools

A Dalamud plugin for FFXIV. It adds a minimal HUD bar, a custom minimap, a quest tracker, emote and virtual position tools, and shortcuts to supported plugins.

## Install

1. Open `/xlsettings` in FFXIV, then go to **Experimental → Custom Plugin Repositories**.
2. Add `https://raw.githubusercontent.com/idricassel/IdrisTools/main/repo.json` and save.
3. Open `/xlplugins`, search for **Idri's Tools**, and install it.

If you already use a local development copy, disable that copy before installing from the repository. Open the menu from the HUD bar or with `/zetrom`. Optional integrations require their corresponding plugins.

## Chat

The chat overlay is enabled by default. To switch back, open **… → Tools → Restore original chat** or turn off **Replace game chat** in settings.

- Use **… → Setup** to arrange tabs, choose sounds and enable local English autocorrect for common typos. Press **Ctrl+Z** immediately after a correction to undo it.
- Type `/` to find commands or `@` to find nearby players and party members. Select with the arrow keys and press **Tab** to complete.
- Right-click a message to quote it, translate it or pin a tell conversation. The overlay keeps up to 200 messages in memory and can restore them after a plugin reload. It clears the history on logout.
- Chat translation is off by default. Translating a message sends its text to Google. Enabling automatic translation for a channel or person sends matching new incoming messages to Google. Personal rules take priority over channel rules. Disable all rules under **… → Tools → Auto-translate**.
- Choose **+ → Write in** to set a language for the conversation. **Preview with Google** sends the draft to Google for translation. Review it and select **Use in draft** to edit it before sending.

## Translator

Open Translator from the HUD menu. Type or paste text, choose a language, and select Translate to send the text to Google. The default destination is Spanish. You can swap languages and copy the result.

Live translation in this panel is separate from the chat settings and is off by default. When you enable it, Google receives the text in the input field after a 450 ms pause, including unfinished drafts. The translator uses Google's web endpoint, which may rate-limit requests.

## Build

Extract [source-0.185.273.zip](source-0.185.273.zip). With the .NET 10 SDK, build `source/IdrisTools.csproj` and set `DalamudPath` to the directory containing the matching Dalamud assemblies. The plugin targets Dalamud API 15.
