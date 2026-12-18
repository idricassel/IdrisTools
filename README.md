# Idri's Tools

A Dalamud plugin for FFXIV. It adds a minimal HUD bar, a custom minimap, a quest tracker, emote and virtual position tools, and shortcuts to supported plugins.

## Install

1. Open `/xlsettings` in FFXIV, then go to **Experimental → Custom Plugin Repositories**.
2. Add `https://raw.githubusercontent.com/idricassel/IdrisTools/main/repo.json` and save.
3. Open `/xlplugins`, search for **Idri's Tools**, and install it.

If you already use a local development copy, disable that copy before installing from the repository. Open the menu from the HUD bar or with `/zetrom`. Optional integrations require their corresponding plugins.

## Translator

Open Translator from the HUD menu. Type or paste text, choose a language, and select Translate to send the text to Google. The default destination is Spanish. You can swap languages and copy the result.

Live translation is off by default. When you enable it, Google receives the text in the input field after a 450 ms pause, including unfinished drafts. The translator uses Google's web endpoint, which may rate-limit requests. It does not read your game chat.

## Build

Extract [source-0.185.260.zip](source-0.185.260.zip). With the .NET 10 SDK, build `source/IdrisTools.csproj` and set `DalamudPath` to the directory containing the matching Dalamud assemblies. The plugin targets Dalamud API 15.
