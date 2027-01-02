# Idri's Tools

A Dalamud plugin for FFXIV. It adds a minimal HUD bar, a custom minimap, a quest tracker, emote and virtual position tools, and shortcuts to supported plugins.

## Install

1. Open `/xlsettings` in FFXIV, then go to **Experimental → Custom Plugin Repositories**.
2. Add `https://raw.githubusercontent.com/idricassel/IdrisTools/main/repo.json` and save.
3. Open `/xlplugins`, search for **Idri's Tools**, and install it.

If you already use a local development copy, disable that copy before installing from the repository. Open the menu from the HUD bar or with `/zetrom`. Optional integrations require their corresponding plugins.

To open **Slappy & Grabby** or **Animation Syncer Plus**, type part of the name in the Apps search field or Spotlight. These integrations appear in search results when available. They stay out of the Apps list, pinned tiles and recent suggestions.

## Game HUD

New installations keep the original FFXIV interface and add a compact plugin bar. Updates keep your saved choices. Game UI replacements stay off when a setting is missing from an older profile.

Open **Settings → Game HUD** to choose individual elements or switch the whole interface at once.

- **Glass game HUD** applies the individual HUD elements you select below it. Turning it on with an empty selection leaves the game interface unchanged.
- **Enable all** turns on the chat overlay, player and party frames, target and focus frames, experience and cast bars, action bars, Combat Dock, quest tracker, full minimap and game menus.
- **Restore vanilla** returns those elements to FFXIV and keeps the compact plugin bar available. Your favorites and fade timing are preserved.

Use **Fade when idle** to set the delay and opacity. Move and resize the game elements through FFXIV's **HUD Layout**. The styled quest tracker keeps the original interactions for quest items, journal entries and map objectives.

**Combat Dock** groups player and target information above the action bars, with a thin experience bar underneath. It starts off even if you previously styled all those bars separately. To use it, turn on **Glass game HUD** and **Combat Dock**. Click the dots beside the bottom row to choose bars, adjust the size or recenter the dock. Drag the dots to move the group.

Your status effects appear above your bars. Outside duties and PvP, hover over the dock to show it. Use **Hide after** in the dots menu to set the delay from 0 to 10 seconds. The same menu lets you turn on **Action descriptions** and **Party list**. The party list fits four members per column and adds a second column for groups of five to eight. Use the arrow on the left to collapse or expand it.

Under **Settings → HUD & menus → Game menus**, choose **Auto** for the seven menu groups, **Compact** for a single button or **Off** to hide them. Right-click a command to add it to Favorites. Click an open panel's icon on the bar to minimize or restore it, or right-click for quick actions.

### Game volume

Click the speaker on the HUD bar to adjust or mute individual game audio channels. Right-click the speaker to mute or unmute all game sounds.

## Arranging windows

Drag a panel title to rearrange it. Drop it in the center of another panel to swap positions. Hold **Shift** while dragging to move the entire group. Drop the group on the bar or use the return arrow to bring it back. You can move a single window by dragging its title directly.

Opening a third panel keeps the group anchored to the bar. If you moved the group yourself, it stays where you placed it.

With three docked panels, one spans the top and two sit side by side below it. **Live Video** always takes the top row when docked. If you also open **Character Customization** and **Quick Sex**, they start on the left and right respectively. You can swap the lower panels until the group changes.

Saved window tabs reopen as separate panels. Tabs within each menu still work as before.

Use **Mission Control** to switch between open panels. **Stage Manager** keeps the active panel in view and puts the others in a side strip. With the layout unlocked, hold or right-click the green window button to position a window or group on the left, in the center or on the right.

Under **Settings → Appearance**, turn on **Smooth transitions** to preview the two **Minimize effect** options. **Genie** pulls the window into its icon. **Scale** shrinks it evenly. Use the replay button to compare them.

After an in-game reload, check the version in the notification or open **Apps**. When there is enough room, the Apps header shows the running version. Click it to open **Settings → About**.

## Chat

New installations keep the FFXIV chat window, tabs and buttons. To use the custom chat, turn on **Replace game chat** under **Settings → Game HUD**. To switch back, open **… → Tools → Restore original chat** or turn off **Replace game chat**.

- **Vanilla messages** uses FFXIV's font, channel colors and message formatting inside the custom chat. This option starts off and preserves your saved custom colors.
- Drag across the message text and press **Ctrl+C**. A short notice confirms whether the text was copied.
- Under **… → Display**, enable **Shrink after 3s · 5 lines** to show the latest lines over the game with a soft shadow. Move the pointer over the chat to expand it. Press **Enter** to type within the compact view.
- The chat follows new messages when you return to the game or show the HUD again. Scroll up to read older messages and use the down arrow to return to the latest one.
- Use **… → Setup** to arrange tabs, choose sounds and enable local English autocorrect for common typos. Press **Ctrl+Z** immediately after a correction to undo it.
- Type `/` to find commands or `@` to find nearby players and party members. Select with the arrow keys and press **Tab** to complete.
- Right-click a player name or linked item to open the corresponding game menu when available. The overlay keeps up to 200 messages in memory and can restore them after a plugin reload. It clears the history on logout.
- Chat translation is off by default. Translating a message sends its text to Google. Enabling automatic translation for a channel or person sends matching new incoming messages to Google. Personal rules take priority over channel rules. Disable all rules under **… → Tools → Auto-translate**.
- Choose **+ → Write in** to set a language for the conversation. **Preview with Google** sends the draft to Google for translation. Review it and select **Use in draft** to edit it before sending.

### Plugin notices

Search for `in:plugin` in **General** or **System** to find plugin notices and pair requests. Recognized requests from **Lightless Sync** and **PlayerSync** also appear in **Activity**. Click the notice to go to the message, then click the link if the plugin provided one. Opening a notice does not accept a request.

To receive alerts about pending plugin updates, enable **Show notification about updates available in chat** under **/xlsettings → Auto-Updates** in Dalamud.

### Tells

Open **Tells** to find a conversation by name, world or message. Use the envelope to show unread conversations and the pencil to start a new one with `First Last@World`. Right-click a conversation to pin it, mark it as read or open a separate window. On narrow layouts, use the back arrow to return to the list.

**Ctrl+R** replies to the latest incoming Tell. **Send a Tell** from the game menu opens the matching conversation when the recipient is available. If the game already has a message in progress or the recipient is unclear, the native editor stays available. Drafts are separate for each recipient and kept in memory during the session.

## Quick Sex playback

Choose an animation from the Idri’s Tools catalog, including entries inside packs. With **Plappy** installed, you can preview compatible animations and choose roles in the panel. Hover over the preview to enlarge it. The colored dots match each role to its figure. Turn **Partner** off for classic solo playback with a Plappy preview. For paired playback through Plappy, both players need Plappy and a Slappy & Grabby connection.

Select **Plappy** in Quick Sex to open its window beside the panel. Select it again to close it. **Alignment** opens the alignment controls.

During Plappy playback, you can choose the next animation and press **Play** to switch. **Stop** uses Plappy's own stop command.

**Nude** uses the same outfit toggle as **Character Customization**. Press it again to restore your previous clothes.

To return to the previous playback method, stop playback and enable **Other Tools → Use classic playback**. Classic playback is also available when Plappy is absent.

### Classic paired playback

Update both players to the same version. Choose **Swap poses**, then press **Play** to switch roles.

**Party sync** coordinates the start of playback. Use **Resync** to adjust the timing without restarting the loops. For ongoing timing corrections, the following player can enable **Quick Sex → Other Tools → Auto resync**. It is off by default. Switching animations with **Dance A/B** works with this setting off.

If you see the wrong pose and **Refresh** appears, use it to reload your partner on your screen. To start both loops over, choose **Other Tools → Playback tools → Force restart both** and confirm within four seconds.

In **Quick Sex**, animation favorites show their category when the pack provides one. Select **DPS Settings** to open the Slappy & Grabby controls beside the panel. If the installed version cannot display them there, choose **Open in Slappy**.

### Dance A/B (experimental)

**Dance A/B** alternates between Step Dance and Harvest Dance when switching compatible animations. It is on by default for new installations. Both players need the option enabled in **Quick Sex → Other Tools → Playback tools** and both dances unlocked. Unsupported animations use their original emotes.

During playback, the plugin uses a temporary Penumbra mod. **Stop** attempts to end the active dance directly, without playing an exit emote. If the loop stays active, press **Stop** again to retry.

With **Party sync** enabled and both players on 0.185.350.0 or later, each client can report when its own dance has ended. If the same dance is still visible on the other screen, the receiving client tries to clear just that lingering animation. This experimental check applies to a confirmed Dance A/B session and leaves a new animation alone.

### Alignment and Live Pose

Open **Quick Sex → Alignment** to use the side panel. Start a looping animation near the surface and choose **Table**, **Wall**, **Pole** or **Low table**. Use **Low table** for beds, chairs and sofas. Surface alignment requires Animation Syncer Plus and, outside GPose, Simple Heels. Animation Syncer Plus may also open its own adjustment window.

Use **Slappy** to fine-tune your position relative to your partner. **Simple Heels** moves or rotates your character. Switching animations or pressing **Stop** clears temporary alignment. A saved position for the new role is applied when it starts. These manual controls work independently of Animation Syncer Plus. **Camera & Heels** remains on the main bar.

The **Live Pose** panel stays open while Simple Heels reconnects to your character. Controls that need the character model become available again when it loads.

Starting or switching animations and pressing **Stop** now leave Live Pose edits in place. To clear a body pose, open **Live Pose** and use its body reset button. Temporary alignment still clears when you switch or stop.

## Gestures & Emotes

Open **Gestures & Emotes** from the HUD bar. The sidebar lists **Face**, **Signs**, **RP Props**, **Together**, **Fun**, **Games** and **Emotes**. **Status** appears when supported by Slappy. In smaller windows, navigation moves to the top. If Slappy & Grabby is unavailable, the game’s emote library opens directly.

In **RP Props**, choose a hand, a category and a prop. The list adjusts to the expanded sections. Look below it for the selected prop’s actions and position settings. In a short window, scroll down to reach the controls.

In **Emotes**, search by name or command, choose a category or select **Unlocked only**. Click the star beside an emote to save it. **Clear filters** in the banner restores the full list and keeps your favorites. Pressing **Play** clears the current temporary animation.

Enable **Slappy & Grabby** to use the gesture tabs. For expressions and signs, switch to **Quick picks** to search and star favorites. If the editor is already open in Slappy, select **Show here** to bring it back.

**Together** includes Hands, Carry, Kiss, Hug and Leash. When available, **Change pose** runs `/slappy cpose`. The button names the action Slappy will change. Carry takes priority over Leash, followed by Hands. Only the person doing the carrying can change the carry pose.

**Fun** includes Phone, Dangle and Balloon. **Games** opens the games available in your version of Slappy & Grabby, including Fight.

With the layout unlocked, drag the purple handle at the bottom to show more rows without changing the text size. Double-click the handle to reset the height. The green button on a detached window expands it vertically and keeps the same width.

## Quick Wheel

Click **Slappy** beside **Wheel** to open the original Slappy & Grabby window or bring it to the front. On narrow panels, look for the hand icon. Right-click **DPS Settings** for quick settings.

With Slappy installed, enable **Wheel** in **Quick Sex**. Right-click the toggle to set a shortcut. Hold the shortcut and left-click an icon to run its action. You can click several actions before releasing the shortcut. Release to close the wheel, or use **Esc** or right-click to cancel. Scroll while the wheel is open to change speed in 5% steps. Drag the **Speed** slider for finer adjustments or right-click it to return to 100%.

During Plappy 1.1 playback, the wheel and slider follow Plappy's controls. For shared speed changes, everyone in the session needs a compatible version. Most loops support 25% to 200%. Some one-shot animations can only speed up. When your DPS is active, Plappy uses Slappy's DPS speed and lets you go down to 0%. Hover over the slider to see why a limit applies.

## Translator

Open Translator from the HUD menu. Type or paste text, choose a language, and select Translate to send the text to Google. The default destination is Spanish. You can swap languages and copy the result.

Live translation in this panel is separate from the chat settings and is off by default. When you enable it, Google receives the text in the input field after a 450 ms pause, including unfinished drafts. The translator uses Google's web endpoint, which may rate-limit requests.

## XIV Mod Archive and Reddit

Open either site from the HUD menu. The panels use separate WebView2 profiles on this computer. Drag a corner to resize a panel when it is open on its own. Double-click the corner to restore its default size.

In **XIV Mod Archive**, browse the site or paste a mod ID or link. Choose **Log In with Discord** to sign in within the panel.

- Click **Download** on a mod you trust. Idri's Tools checks the package and queues it for import in Penumbra. If the panel cannot match a download to your click, it asks for confirmation.
- For a ZIP containing several packages, choose the one to import. For files hosted elsewhere, download them in your browser and choose **Import file**. Supported formats are PMP, PCP, TTMP, TTMP2 and ZIP, up to 4 GiB.
- Open **Penumbra** to check the import result and enable the mod in your chosen collection. Use **Downloads** to find the saved files.

## Optional glove rings

With a compatible Nocturne mod enabled in Penumbra, Idri’s Tools uses Glamourer to show rings on both hands when you wear gloves. It uses the left ring appearance only when that slot is empty. Your equipped gear stays unchanged. Remove the gloves to return to the regular hand models, or disable **Anillos con guantes** in Nocturne. The ring models are distributed separately.

## Optional body piercings

For a female Miqo'te using a compatible Momokun mod, enable **Body Piercings** in Penumbra. When a top replaces the base torso, Idri’s Tools uses Glamourer to show the jewelry through an empty appearance slot. It checks the right ring, wrist and neck in that order. Returning to the base torso or disabling the option removes the temporary appearance.

The mod uses the right **Gysahl Ring**, **Empyrean Bracelet** and **Empyrean Necklace** models. If every slot is occupied, your chosen accessories take priority. Clothing can still cover the jewelry. The models are distributed separately.

## Build

Extract [source-0.185.390.zip](source-0.185.390.zip). With the .NET 10 SDK, build `source/IdrisTools.csproj` in Release mode and set `DalamudPath` to the directory containing the matching Dalamud assemblies. The plugin targets Dalamud API 15. The published build uses `-p:DebugType=None -p:DebugSymbols=false`.
