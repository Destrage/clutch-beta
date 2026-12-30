# Testing guide

Thanks for helping test Clutch! This guide walks through everything Clutch can do, one scenario
at a time. You don't have to do all of it: pick the parts that match how you'd really use it
(streaming, recording, clipping games, video calls…), and come back for more later.

**How to use this guide**

- Each scenario has **steps** and what **you should see**. If something doesn't match, that's a
  bug worth reporting, even if it seems small.
- Anything confusing, slow or annoying counts too: report it as a **Suggestion**.
- Use the [Bug report](../../issues/new?template=bug.yml) or
  [Suggestion](../../issues/new?template=suggestion.yml) form. One issue per problem.
- Tick a scenario off in your head (or in a note) as you go, and say in the issue which scenario
  number you were on, e.g. "4.2".

**Logs.** For crashes and anything technical, attach the newest file from Clutch's logs folder:

- Windows: press Win+R, paste `%APPDATA%\Clutch\logs` and press Enter.
- Linux: `~/.config/Clutch/logs`.

**Tips**

- Almost everything can be undone with **Ctrl+Z** (redo: Ctrl+Shift+Z).
- **Ctrl+K** opens the command palette, which can run any action by name.
- Before streaming publicly, you can test going live to an unlisted YouTube stream or a
  test channel.

---

## 1. Install and first start

**1.1 Install (Windows)**
1. Run `Clutch-<version>-x64.msi`. If SmartScreen warns, click *More info → Run anyway*.
2. On the **Shortcuts** page, leave "Add Clutch to the Start menu" checked; tick the desktop one
   if you want it.
3. Finish with "Launch Clutch" checked.

You should see: Clutch opens. Clutch shows up when you type "Clutch" in Windows search, and on
the desktop if you ticked it.

**1.2 Install (Linux)**
1. `chmod +x Clutch-*.AppImage`, then run it.

You should see: Clutch opens. If something is missing (PipeWire, a portal, a keyring), Clutch
should tell you in plain words instead of failing silently.

**1.3 First-run setup**
1. Pick a purpose: basic setup, streaming games, talking to camera, recording videos, or
   vertical video.
2. Read the list of what Clutch found (screen, webcam, mic, encoder).
3. Try once with **Choose the resolution myself** too (you can make a new setup later, see 2.6).

You should see: a ready scene matching your choice, your screen or game in the preview, your
webcam placed sensibly, and your mic in the sound controls with noise suppression on.

**1.3b Choosing what the setup includes**
1. In the first-run setup (or **New setup…**, see 2.6), pick **Streaming games**.
2. Untick the webcam, then pick **Talking to camera** and back.
3. Tick or untick chat, alerts and the "Starting soon" / "Be right back" scenes, then
   **Get started**.

You should see: the webcam stays unticked when you switch purpose, and Talking to camera then
uses your screen. The new setup has exactly what was ticked: with the defaults, a chat overlay
in the lower left, an Alerts source, and Starting soon and Be right back scenes with large text.
Recording and Vertical video start with chat, alerts and break scenes unticked.

**1.3c Basic setup**
1. Make a new setup (**New setup…**, see 2.6) and keep **Basic setup**, which is selected when
   the window opens.
2. Click **Get started** without changing anything.
3. Make another one with Basic setup and tick the webcam.

You should see: one scene named "Main" at 1080p 30 fps with your screen, your mic with noise
suppression and desktop audio, and nothing else. With the webcam ticked, it sits in a corner over
the screen.

**1.3d Guided tour**
1. Make a new setup (setup menu → **New setup…**) and finish it. Choose **Show me around**.
2. Go through every step with **Next** and **Back**, then try it with the keyboard only
   (Tab, Enter, arrow keys).
3. Start it again from Settings → **About** → **Take the tour**, and close it with **Esc**.
4. Start it once more and press **Record** (or your record hotkey) halfway through.

You should see: each step highlights the right part of the window with a card next to it that
fits on screen, the step count matches what's shown, and the tour closes when recording starts.
The tour starts with scenes and sources and leaves setups and canvases for later. Hover the top
bar's buttons and read the hints in Settings → Stream and Recording. Was anything in it unclear,
or missing?

**1.3f Game setup keeps private things off stream** (Windows)
1. Make a new setup with **Streaming games**, with no game running.
2. Look at the preview, the knobs and **In this scene**.
3. Start a game in fullscreen or borderless, with Discord or music playing.

You should see: without a game, a pill on the preview says what's missing (the game capture
"Waiting for a game…"), and the desktop never shows. Desktop audio's knob starts muted and the
Screen layer starts hidden. With the game running, you hear the game on its own knob but not
Discord or music.

**1.3e Import from OBS** (if you use OBS Studio)
1. Setup menu → **Import from OBS…**. Pick one of your scene collections, and your OBS profile
   under **Settings**.
2. Try once with **Import my stream key** ticked, and once without.
3. Read the report, then look through the new setup's scenes.

You should see: your scenes in the same order, each item in the same place and size, your
webcam, mic and windows matched, and the report explaining everything that didn't come over.
Tell us what came over wrong or not at all (a screenshot of the OBS scene next to Clutch's helps).
Your existing Clutch setups must be unchanged.

**1.4 Upgrade**
When a new beta comes out, install it over the old one.

You should see: your scenes, settings and stream keys are all still there.

**1.5 Performance profiles**
1. Open Settings → **Performance**. Check that "This PC" names your graphics card, its
   encoder, your processor cores and memory correctly.
2. Click **Optimize for this PC**. Read the list of changes, then **Apply**.
3. Play a game for 10+ minutes with clip mode on (and recording, if you like). Compare your game's
   FPS with Clutch closed.
4. Try **Gaming** and **Quality** too, and **Undo last profile change**.
5. Change something by hand on the Recording page: Performance should now say Custom.

You should see: a recommendation that makes sense for your PC, a change list that only lists
real changes, and little to no FPS loss in Gaming or Balanced. If your game stutters while
recording, a message should offer **Use a lighter profile**.

**1.5c Basic** (especially on older laptops and PCs without an NVIDIA or AMD card)
1. Settings → **Performance** → choose **Basic**. Read the suggestions under it, tick one,
   then **Apply**.
2. Play a game while recording, then while streaming. Note your game's FPS with Clutch closed,
   with Gaming, and with Basic.
3. Play the recording back.

You should see: the recording at 720p and 30 fps (from a 60 fps canvas), a preview that updates
more slowly while recording, and the preview and scenes otherwise unchanged. Tell us your PC
(processor, memory, graphics) and the three FPS numbers.

**1.5d Graphics card** (PCs with two graphics cards, such as gaming laptops)
1. Settings → **Performance** → **Graphics card**: read what Automatic chose and why.
2. Pick the other card, restart Clutch, and record a game for a few minutes. Then go back to
   **Automatic**.
3. Open the encoder list on the Recording page.

You should see: the picker keeps the card you picked (before 0.15.5 it went back to Automatic),
the choice applies after the restart, recording works on both cards, and encoder
names say which card they run on. Tell us your two cards and your game's FPS with each.

**1.5b Upload speed and stream bitrate**
1. Add a platform (Twitch, YouTube, Kick or Facebook) if you have none yet, then open
   Settings → **Performance** and click **Optimize for this PC**.
2. Watch **Your connection** count up to 100%, then read the change list.
3. Click **Test again** a few times, at different times of day.
4. If you can, try a slow connection (a phone hotspot) and Optimize again.
5. Turn your Wi-Fi off, click **Test again**, and turn it back on.

You should see: an upload speed close to what a speed test website shows. Each bitrate change says
"limited by your upload" or "the platform's maximum", and Twitch never goes above 6000 kbps or Kick
above 8000. On a slow connection, a yellow note suggests 720p or 30 fps. With Wi-Fi off, a clear
"Couldn't test your upload" message, and nothing else breaks. Tell us your measured speed, your
real upload speed and the bitrates Clutch picked.

**1.5e Several streams at once** (0.20.1; most useful with an older or smaller graphics card)
1. Set up two platforms with different bitrates on one canvas, and a third on a second canvas.
2. Don't run Optimize yet. Click **Go Live**, read any warning, then cancel.
3. Close your game, stop recording and clip mode, then open Settings → **Performance** and click
   **Optimize for this PC**. Read the line about your graphics card's encoder, then **Apply**.
4. Go live for 10 minutes with a game running and watch the health alerts.
5. If nothing was lowered, set every stream to the **Quality** preset and click **Go Live** again.

You should see: no graphics card warning in step 2 if you updated from an older version (a new
install tests the card on its first start). If your card has enough room, Optimize changes
nothing because of it. If it doesn't, the line shows how busy the encoder is before and after, and
the changes say what each stream becomes. When the streams are too much for the card, "Go live
anyway?" names the largest ones and offers **Optimize**. After Apply, no "encoder is overloaded"
message while you stream. Tell us your graphics card, the percentages and whether the stream stayed
smooth.

**1.6 Updates** (from 0.3.5 beta 4 on)
1. Open Settings → **Updates** and click **Check now**.
2. When a newer beta comes out, leave Clutch running for a while (it checks every 6 hours), or
   click Check now again.

You should see: "You're up to date" for now. When a new version is out, it downloads by itself
(the default) and **Restart to update** appears in the top bar; closing Clutch installs it. Try
*Tell me when one is out* too, and tell us if anything about it surprises you.

---

## 2. Building scenes

**2.1 Scenes**
1. Add a scene (**+** next to Scenes, or Ctrl+Shift+N), rename it (F2), duplicate it, delete it.
2. Click between scenes.

You should see: the preview switches instantly; undo brings back a deleted scene.

**2.2 Add each kind of source** (Add source, or Ctrl+N), one at a time:
- **Display capture**: your whole screen. Try the cursor toggle and, with two monitors, the
  monitor picker.
  If your monitor supports HDR, turn on Windows HDR (Settings → Display → Use HDR) and compare
  the preview with your screen, then do the same with an HDR game and an Auto HDR game in Game
  capture. Also try the **HDR screens** option and switching HDR off while capturing.
- **Window capture**: one app's window. Close and reopen that app: Clutch should pick it up again
  by itself.
- **Game capture** (Windows): a game, ideally in borderless fullscreen.
- **Video capture device**: webcam or capture card. Try a different resolution or frame rate.
- **Image**: PNG, JPEG, WebP or an animated GIF.
- **Color** and **Text**: try font, outline, shadow, gradient.
- **Media**: a video or audio file. Try a playlist (several files or a folder), loop, shuffle,
  and images mixed in for a slideshow. Use play/pause, previous/next and the position bar.
- **Browser**: a web page, for example an alert or chat widget URL. Click **Refresh**.
- **Application audio**: the sound of a single app (e.g. Spotify or Discord).

You should see: each source appears in the preview (or in the sound controls for audio-only
ones) without stutter, and its settings apply right away.

**2.3 Arrange things on the canvas**
1. Drag a source to move it; drag its corners to resize; rotate it.
2. Alt+drag an edge to crop.
3. Move it near edges and other sources: it should snap, with guide lines.
4. Nudge with the arrow keys.
5. Try the quick buttons: Full screen, Center, the four corners, Fit (Ctrl+F), Stretch,
   Reset (Ctrl+R).
6. Reorder (Ctrl+] / Ctrl+[), group (Ctrl+G), hide/show and delete (Del) sources.

**2.3b Source settings**
1. Select a source and switch between the **Source**, **Layout**, **Look** and **Sound** tabs.
2. Fold and unfold a panel by its header; close and reopen Clutch.
3. Drag a slider (opacity, volume, a filter value), Shift-drag it, click it and type a value,
   and use the arrow keys on it.

You should see: only the tabs that apply to that source, the same tab and folded panels after
reopening, and sliders that follow the pointer (finely with Shift) and take typed values.

**2.4 Video filters**
Add filters to a source (color correction, LUT, chroma key / green screen, luma key, crop/pad,
blur, sharpen, image mask, custom shader), reorder and remove them.

You should see: the effect live in the preview; removing the filter restores the original.

**2.4b Interactive browser sources**
1. Add a Browser source with a page that has buttons (a web page, or a local HTML file).
2. In its settings, turn on **Interactive**.
3. Click its buttons, scroll it and type in it, right in the preview. Press **Esc** when done.
4. Hold **Alt** and drag it: it should move like any other source.

You should see: clicks land exactly where you click, even if the source is scaled, cropped or
rotated, and Clutch's own shortcuts work again after Esc.

**2.5 Multiple canvases** (e.g. horizontal and vertical at once)
1. Use the canvas tabs above the preview to add a vertical canvas (1080×1920).
2. Build a scene on it using the same webcam as the horizontal canvas.
3. Rename and remove a canvas, then undo.

You should see: the same webcam works on both canvases at once without "device busy" errors.

**2.5b Canvas menu and copying scenes**
1. With two canvases, click the arrow on a canvas tab: **Duplicate as…** 1440p, then
   **Stream and record this canvas** on the copy.
2. Hover a scene card and **Copy to canvas** onto the vertical canvas.
3. Go Live and pick the canvas in the **Canvas** choice.

You should see: the copy has every scene, scaled to the new size; tabs say what they feed
(e.g. "Stream · Record") and turn red while live; the copied scene fits the vertical canvas; and
the stream comes out at the chosen canvas size, with the "Going live" message naming it.

**2.5c Canvas settings and backgrounds**
1. On a vertical canvas, open **Canvas settings…** from the tab's arrow. Change it to 60 fps,
   then to 2K (1440 × 2560) with **Scale items to the new size** on, and apply. Press Ctrl+Z.
2. Set the **Background** to a gradient.
3. Start a recording on that canvas and open Canvas settings again.

You should see: items keep their place at the new size; one Ctrl+Z puts everything back; the
gradient shows wherever nothing covers the canvas; while recording, size and frame rate are
locked with a hint and the name and background still change.

**2.5d Filling the space around a game**
1. Put a Game capture (or a webcam) on a vertical canvas, fitted (**Fit**, Ctrl+F).
2. In its **Layout** tab, set **Fill empty space** to **Frosted**, then **Color**, then
   **Gradient**, then **None**.

You should see: the game stays in the middle; Frosted shows a blurred copy of it above and below
that moves with it; Color and Gradient show what you picked; None shows the canvas background.
Frame rate and render time in the status bar stay about the same with Frosted on.

**2.5e Colour picker and eyedropper**
1. Click a colour swatch (a Color source, text colour, a filter colour) to open the picker. Drag
   in the ring and the square, change opacity, type a hex value.
2. Set a Color source's **Style** to Linear, then Radial gradient. Add and remove colours, and
   change the angle, centre and size.
3. Click the eyedropper, then click a colour in another app (a browser, Discord), on another
   monitor if you have one, and in the Preview. Try again and press Esc.

You should see: the change live while dragging and one Ctrl+Z for the whole pick; the picked
colour matching what was under the pointer, without the click doing anything in that app; the
last colours you picked under **Recent**; Esc puts the colour back. On Linux the eyedropper
picks from the Preview.

**2.5f Scenes on several canvases**
1. Duplicate your main canvas (2.5b) so both have the same scene names. Switch scenes on one.
2. Turn off **Switch scenes with other canvases** in one canvas's menu and switch again.
3. Put an Application audio source (e.g. Discord) only in one scene, and keep the two canvases
   on different scenes (with step 2's switch off).

You should see: in step 1 both canvases change scene together, with the same transition; in step
2 only the canvas you switched changes; in step 3 the mixer lists Discord only while you're on the
canvas whose scene has it, and only that canvas's recording or stream carries it.

**2.5g Masks and edges**
1. Select your webcam (or any source), open the **Look** tab and click **Circle**, then
   **Rounded** and drag its corner radius.
2. **Edit mask on the preview**: draw a rectangle and a freehand shape, set one to **Cut**, move
   a handle, then **Done editing**. Try **Invert**.
3. Add **Thin border**, then **Neon glow** and **Soft shadow**; change their colours and sizes.
4. Record a few seconds, and stream if you can.

You should see: everything outside the shape see-through, soft edges where you add feather, and
the border, glow and shadow following the shape, the same in the preview, the recording and the
stream, with no extra dropped frames.

**2.5h Show and hide animations**
1. On a source's **Look** tab, open **Transitions** and set **Show** to **Pop** and **Hide** to
   **Slide**.
2. Hide and show it with its eye button, then with a hotkey (Automation, a **Show/hide** step).
3. Hide it and show it again quickly, before the animation ends.

You should see: it pops in and slides out; changing your mind halfway turns it around smoothly
instead of jumping.

**2.6 Setups** (the pill in the top bar)
1. **New setup…** (runs the first-run setup again; try cancelling it too), **Rename…**,
   **Duplicate**, **Delete…**.
2. Switch between setups.
3. Try switching while recording.

You should see: switching swaps all scenes and sounds; while recording or live, switching is
blocked with a clear message.

**2.7 Stream templates**
1. **New setup…** → **Start from a stream template**. Pick a style (Frost, Neon, Arena or
   Clean), **Both, switching together** and **With my camera**, then **Create setup**.
2. Switch between Starting Soon, Live, Be Right Back and Ending on both canvases.
3. In another setup, add a template with the **Templates** tile in the scene strip, this time
   with **No camera**. Then press Ctrl+Z.

You should see: four scenes on each canvas, laid out for that canvas's shape; the camera, game,
chat and name plate gliding to their new place, with the template's stinger covering the switch;
with No camera, the plate, chat and text filling the camera's spot; Ctrl+Z removing the whole
template at once. Tell us which style you tried and whether anything overlaps or is cut off.

**2.7a Ultrawide canvases**
1. Click **Add canvas** and pick one of the **Ultrawide** sizes, such as 3440 × 1440.
2. Add a template to it with the **Templates** tile. Switch between its four scenes, with your
   camera and chat showing.
3. **New setup…** → **Start from a stream template**, and pick **Ultrawide 21:9** as the canvas.

You should see: scenes that fill the whole width, nothing stretched, your camera inside its frame
and the chat at the right. The new setup has one 2560 × 1080 canvas. If you stream in ultrawide,
tell us how it looked on the platform.

**2.7b Template details**
1. Open the **Templates** tile. Read the labels and hints under **Channel name** and **Stream
   topic**.
2. Open **More details (optional)**. Fill in a **Category** (a game, or something like Just
   Chatting), an accent color like `#ff6a3d`, a logo with
   **Browse…** and two rotating lines, then **Add scenes**.
3. Open the **Variables** dock.

You should see: each field says what it's for; More details is closed until you open it; the
scenes show the category, color, logo and lines you typed, and the Variables dock lists the same
values. A color the template can't read shows a message in the window instead of adding.

**2.8 Stream variables**
1. In a template setup, open the **Variables** dock. Change the channel name, topic, game and
   accent color, then click **Apply**. Press Ctrl+Z, then Ctrl+Shift+Z.
2. Start the `starting` countdown with `2` (minutes), then with a clock time like `21:00`.
3. Add a text source with `{game} for {uptime}` in it.
4. In a source's settings, click a setting's link button and pick a variable, then **Unbind**.

You should see: every scene on every canvas changing at once on Apply, and back with one Ctrl+Z;
the countdown counting on the page; empty values hidden and long ones fitting; the text source
following the game; a bound setting showing the variable's value until you unbind it.

**2.8b Variables page and names**
1. Restart Clutch. Without opening the Variables dock, open **Automation** → **Variables**.
2. Start a countdown there and watch it for a few seconds.
3. Add a variable called `Game` when `game` already exists, then rename another variable to
   `GAME`.
4. With a window capture, make a variable from its **Window** setting (link button → **Make a
   variable from this**) and open its list.

You should see: your variables listed straight away and the countdown ticking; both names
refused with "There's already a variable called “game”"; windows listed as "Title
(program.exe)".

**2.8c Variable suggestions**
1. In a text source's **Text**, type `{vie`. Move with Up and Down, then pick `viewers.total` with
   Enter. Press Ctrl+Z once.
2. Type `{` again and press Escape, then type `{{`.
3. Type `{viewrs.total}`.

You should see: a list under the field with each name's group and current value, narrowing as you
type; the pick written as `{viewers.total}` with the cursor after it; one Ctrl+Z taking back only the
pick; Escape closing the list and `{{` not opening it; "No variable named {viewrs.total}" under the
field.

**2.8d Variables for this scene**
1. Open the **Variables** dock in the studio and switch between scenes.
2. On **This scene**, add a variable. Then change a value without clicking **Apply** and switch scenes.
3. Switch to **All**, then open **Automation** → **Variables**.

You should see: the list following the selected scene, or a line saying the scene doesn't use any
variables; the new variable and the unapplied edit staying in the list; every variable under All
and on the Automation page.

**2.9 Avatars: a character instead of your face**
1. Add a **Video capture device** with your webcam. On the **Source** tab set **Avatar** to **Avatar only**.
   You should see: a character on a see-through background, never your camera picture.
2. Turn your head, blink, talk, smile, raise your eyebrows and look to the side.
   You should see: the character does the same, and holds still when you do. Try it with little light too, and tell us what
   shakes or doesn't follow.
3. Choose **Mask on my face** and move around, then cover the camera with your hand and take it away.
   You should see: the mask stays on your face. When the camera is covered, the character on a plain card. Your
   face should **never** show, not even for a moment. If it does, please report it.
4. Start recording and set **Avatar** to **Off**.
   You should see: Clutch asks before it shows your face.
5. Press **My characters…** → **Create**. Change the parts and colors, press **Surprise me**, name it and **Save**.
   You should see: your camera uses it, and it's in the **Character** list of other cameras and after a restart.
6. If you have a **VRM** avatar or a **GLB** model: **My characters…** → **Import a file…**.
   You should see: the model in the preview, who made it and its license. Tell us if a model looks wrong.
7. Try the anime characters (Twin tails, Headset boy, Cat girl, Dragon girl), and in **Create** a few hats on different heads.
   You should see: the eyes close when you blink, and hats sit on the head without the hair or ears poking through.
8. If you have an older or weaker PC: compare your game's FPS and **Stats** with the avatar on and off.

**2.10 Turn a camera off**
1. Right-click your webcam in the studio and choose **Turn camera off**.
   You should see: the picture goes, the source says "Camera is off", and the webcam's light goes out. Another app can
   use the camera. (If the light stays on, check that the webcam's microphone isn't in use.)
2. Restart Clutch and select the camera.
   You should see: it's still off, and the light stays out.
3. Choose **Turn camera on**, then turn it off and on again quickly.
   You should see: the picture comes back each time, with the same avatar, crop and filters.
4. Add the same webcam to another scene as a new source and turn one of the two off.
   You should see: both are off.
5. While recording, turn the camera off and press **Ctrl+Z**.
   You should see: Clutch asks before it turns the camera on. The recording doesn't stutter.

---

## 3. Sound

**3.1 Sound knobs** (each audio source has a round knob)
1. **Drag up/down**, **drag left/right** or **scroll** on a knob: the volume changes and the dB
   value shows (right raises it, left lowers it).
2. **Single click**: nothing should happen.
3. **Double-click**: mutes (crossed-out speaker, dimmed). Double-click again to unmute.
4. **Ctrl+click**: volume back to 0 dB.
5. Talk or play something: the knob should glow with the level.

**3.2 Sound settings**
1. Click a source's **name** under its knob to open its settings. Close with the **×** or Esc.
2. Try **Hear on my speakers**, balance, sync offset and the track buttons.

**3.2b Dragging and typing levels**
1. Select a sound source in the studio and open the **Sound** tab on the right. Drag **Volume**
   slowly from one end of the bar to the other.
   You should see: the value follows the mouse all the way from -∞ dB to +26 dB, and the panel
   doesn't slide sideways.
2. Click **Balance** without dragging.
   You should see: an edit box showing **0** (not 0.50).
3. Type **-30** and press Enter.
   You should see: Balance reads **L 30**.
4. Click Volume to type in it, then press the Balance slider.
   You should see: the Volume box closes and keeps what you typed.
5. Open a sound's settings from a knob on the Live deck and repeat step 1 there.

**3.3 Voice effects**
1. On your mic's settings, turn on "Hear on my speakers" (use headphones!).
2. Try each **Voice** preset: Deeper, Higher, Robot, Radio, Cave, Echo, then Off.
3. Fine-tune the voice filters it added.

You should see: the effect within a moment, with no crackling or noticeable delay.

**3.4 Audio filters**
Add and remove noise suppression, noise gate, compressor, gain and limiter on your mic.

**3.4b Strong noise suppression**
1. On your mic's Noise suppression filter, set **Strength** to **Strong**.
2. Talk while typing and clicking, then record a minute of it, or stream for 10+ minutes.
3. Try **Amount** at 50%.

You should see (and hear): typing and clicks mostly gone and your voice clear, with no gaps or
crackling over a long session. At 50% some of the original sound comes back.

**3.5 No double sound**
1. Have a game or window capture with **Capture audio** on, plus Desktop audio.
2. Play a media source with "Hear on my speakers" on.
3. Record 30 seconds and listen back.

You should see (and hear): every sound exactly once in the recording, no echo or doubling.

**3.6 Sound heard twice**
1. Have a Game capture with **Capture audio** on, Desktop audio on, and an Application audio
   source for Discord.
2. Hover the dot on Discord's or Desktop audio's knob.

You should see: a warning that Desktop audio also carries Discord, saying what to change.

**3.7 Removing a sound**
1. Right-click the Desktop audio knob and choose **Remove** (or **Remove** in the **⋯** menu on its
   mixer row).
2. Press Ctrl+Z. Remove it again, then add it back with **+** (Add audio source) in the mixer.

You should see: the knob goes away and comes back with undo, and Desktop audio can be added again.

**3.8 Too loud**
1. Turn your mic up and shout, or play something loud through a media source.
2. Click the red dot on the knob, and the **CLIP** marker in the mixer.

You should see: a red dot on the knob and a lit CLIP marker after a peak at 0 dB, with a "Too
loud" hint; both stay until you click them.

**3.9 Push to talk**
1. Open your mic's sound settings. Under **Push to talk**, choose **Push to talk**, click
   **Set key** and press a key (for example V).
2. Record or stream, with a game in front: talk without the key, then hold it and talk, then let
   go mid-sentence.
3. Hold the **TALK** button under the mic's knob (and on the Live deck) instead of the key.
4. Mute the mic and hold the key. Then try **Push to mute**, and a **Release delay** of 0 and of
   1000 ms.
5. Pick a key a macro hotkey already uses.

You should see: silence without the key; your voice while it's held and for the delay after (no
click or pop); TALK and the deck's microphone button light up (PUSH TO TALK becomes TALKING)
while you're heard; a muted mic stays silent and still shows muted; push to mute does the
opposite; a warning naming the macro that uses the key. On Linux the key works only while Clutch
is in front.

**3.9b Mouse button as the key**
1. In your mic's **Push to talk**, click **Set key** and press your mouse's back (side) button.
2. With a game in front, hold the button and talk; then try the forward button and the middle
   button (click the wheel).
3. In **Automation**, give a macro a hotkey: click **Set hotkey** and press Ctrl plus the forward
   button. In a game, press the button alone, then Ctrl plus the button.
4. Do the same for a reaction pad's **Hotkey**.

You should see: the key shown as Mouse4 (back), Mouse5 (forward) or Mouse3 (middle); your voice
only while the button is held, and the game still reacts to the click; the macro runs only with
Ctrl held; the pad plays from its button. Typing in a text field never picks up a mouse button.
On Linux mouse buttons work for push to talk only while Clutch is in front.

**3.10 Resetting levels**
1. Change a source's volume, balance and sync offset, and a filter's settings.
2. Click the small reset arrow next to one of them, then **Reset levels**, then the arrow in a
   filter's header. Press Ctrl+Z after each.
3. Hover a knob that isn't at 0 dB and click the arrow under its ring.
4. Click the reset arrow at the top of the Audio mixer once, then again.

You should see: each arrow only while its value isn't the default, and gone after the reset; Reset
levels puts volume, balance and sync back (mute and filters stay); Ctrl+Z undoes each reset in one
step; the mixer asks for a second click and then puts every volume back to 0 dB.

---

## 4. Recording

**4.1 Basic recording**
1. Click **Record**, wait a minute, stop.
2. Open the recording (Clips view → **Recordings** tab).

You should see: smooth video, in-sync audio, the correct length, and a file named after the
setup and canvas ("Apex - Main - Clutch 2026-12-05 01-27-07").

**4.2 Long recording**
Record for 30+ minutes while gaming or browsing.

You should see: no growing delay between audio and video, no stutter, and no audio-dropout
alerts.

**4.3 Recording several canvases**
With two canvases (2.5), set recording to record every canvas.

You should see: one file per canvas, named after it.

**4.4 Recordings in the Clips view**
In the **Recordings** tab: play, rename, favorite, tag, show in folder, copy, trim (**Save as new
clip** and **Replace**) and delete a recording.

**4.5 Lighter on your PC**
1. Record (or stream) a game for 10+ minutes with an NVIDIA or AMD encoder.
2. Keep Clutch's window in front for a while, then play with Clutch behind the game or on
   another screen.

You should see: no lost frames in the recording, a smooth preview while Clutch is in front, and
Clutch's processor and graphics use in Task Manager at or below what the last version used.

**4.6 A track for each source**
1. Check that Settings → Recording → **Separate track for each source** is on.
2. Record a game for a minute with your mic and Discord on, staying quiet on one of them.
3. Open the file in an editor (or a player that lists audio tracks).

You should see: the mixed track first, then one track per sound named after it (the game, your
mic, Discord); a sound that stayed silent the whole time has no track; no dropped frames and no
gaps in the sound.

**4.7 A source in its own file**
1. Right-click your webcam or game capture in the studio and choose **Record this source**. Wait a
   minute, then click the red dot next to it twice.
2. Right-click it again and turn on **Record with every recording**. Click **Record**, hide the source
   for a while, then stop.
3. If you use an avatar: do step 1 with that camera.
4. Do step 2 during a game, and while you stream if you can.

You should see: step 1 makes one file with only that source. Step 2 makes two files that show the same
moment at the same time, and the source's file keeps showing it while it's hidden. The game's file has the
game's sound first and the full mix second. A camera with an avatar never shows your face. No stutter in the
game and no lost frames in Stats.

**4.8 Record only sources**
1. In Settings → **Recording**, set **Record button** to **Only sources in their own files**.
2. Turn **Record with every recording** on for one or two sources. Start and stop with the **Record**
   button, then with your record hotkey.
3. Turn it off for every source and click **Record**.

You should see: one file for each of those sources and none of the canvas, with the timer running as
usual. In step 3 nothing starts, and a message says how to turn a source on.

**4.9 A source without the full mix**
1. In Settings → **Recording**, under **Sources in their own files**, turn **Include the full mix** off.
2. Record your game capture and your webcam with **Record this source**.
3. Turn the switch on again and record the game once more.

You should see: in step 2 the game's file has one sound track, with only the game. The webcam's file still has
the full mix. In step 3 the game's file has both tracks again.

---

## 5. Clips

**5.1 Replay buffer by hand**
1. Start the replay buffer from the controls panel.
2. After something happens, click **Save clip** (or Ctrl+Shift+R).

You should see: a new clip in the Clips view with the last seconds.

**5.2 Clip mode and the clip hotkey**
1. Settings → Clips: turn on **Clip mode**, keep the hotkey **F8** (or set your own), turn on
   **Sound when saved**.
2. Start a game. If Clutch asks "Is … a game?", answer.
3. Play, and press the hotkey a few times.

You should see: a sound each time, and clips tagged with the game's name in the Clips view, even
though you weren't recording or streaming. The hotkey should work while the game has focus.

**5.3 Auto-clip** (Counter-Strike 2, Dota 2 or League of Legends)
1. Settings → Clips → Auto-clip: **Connect** your game (restart CS2/Dota 2 afterwards).
2. Under **Rules for**, choose the events you want and the seconds before/after.
3. Play a match.

You should see: clips of your kills/wins/objectives saved by themselves; events close together
merged into one clip (up to **Longest clip**). Spectating someone else must not create clips.

**5.3b PUBG events**
1. Turn on replays in PUBG's settings. In Clutch: Settings → Clips → Auto-clip → **Connect** PUBG.
2. Record (or keep clip mode on) and play a Battle Royale match to the end.

You should see: after the match, your kills, knocks, death and win as ticks in the recording's
player, and clips of them when the replay buffer still held them.

**5.3c Fortnite and Rocket League events**
1. Turn on **Record Replays** in Fortnite, or **Auto Save Replays** in Rocket League. In Clutch:
   Settings → Clips → Auto-clip → **Connect** the game.
2. Record and play a match to the end.

You should see: after the match, ticks in the recording's player for your eliminations, knocks,
death and win (Fortnite) or your goals and win (Rocket League).

**5.4 Managing clips**
Play, rename, favorite, trim, copy, show in folder and delete clips; filter by game.

**5.4a A bigger clip library**
1. Give a few clips tags (in their details), then filter by **Tag**.
2. Ctrl+click several clips, Shift+click a range, Ctrl+A for everything; favorite, add a tag,
   **Make a montage** and delete with the selection.
3. Switch between **Grid** and **List**, and move the pointer across a thumbnail in the grid.

You should see: the filter showing only clips with that tag; actions applied to every selected
clip; the list showing game, tags, length, date and size; the thumbnail following the pointer
through the clip.

**5.4b Clip player**
1. Double-click a clip (or a recording) in the Clips view.
2. Try Space, Left/Right and M. Click a tick on the seek bar.
3. Trim: drag the two handles on the trim bar, then set the start and end from the playback
   position with **Set**.

You should see: the clip plays inside Clutch, smooth and with sound in sync, on your monitoring
device only (not in a running stream or recording). Clicking a tick jumps just before that
moment; while trimming, the player loops the part you keep.

**5.4c Clip from a marker**
In a recording with ticks (5.3, 5.3b or 5.3c), click a tick, then **Save as new clip**.

You should see: the trim set around that moment, and a new clip of it in the Clips view.

**5.4d Hearing one source**
1. Play a clip or recording made with a track for each source (4.6).
2. Under **Hear**, turn off **Full mix** and pick only the game, then the game and your mic.
3. Trim the clip with **Save as new clip** and play the new one.

You should see: only the sounds you picked; the new clip keeps every track.

**5.4e Clips you add yourself**
1. In **Clips**, press **Open folder**. Close Clutch, then copy a video file (an .mkv or .mp4
   from a recording) into one of the game folders there.
2. Start Clutch and open **Clips**. Wait a few seconds.
3. Hover over its thumbnail, play it, then make a montage from only that clip.

You should see: its real length and a thumbnail, listed under that game; the hover preview and
trim work; the montage is as long as the clip.

**5.4f Player and volume**
1. Play a clip, then click another clip while it plays.
2. Play it and drag the volume slider down slowly to near the bottom.

You should see: the second clip waits at 0:00 with the play button showing. The sound gets
quieter all along the slider and is very quiet near the bottom.

**5.4g Make a short**
1. Select a clip, trim it a little, and press **Make a short**.

You should see: a panel with a 9:16 preview, **Part of the clip** set to your trim range, and a
title from the clip (its name, its best moment or its category, then #shorts).

2. Press **Edit template**, set an **Intro** and **Outro**, change the shape to 16:9, then back to
   9:16, and press **Done editing**.

You should see: the preview and length update each time; the summary under the slider gives the
new length.

3. Type your own title, then pick another template (press **New** first to make one).

You should see: your typed title stays; the description and tags follow the template.

4. Press **Save**.

You should see: a progress bar, then the file shown in your file manager, in the `Montages`
folder. It plays with the intro and outro, in the shape you picked.

5. With YouTube connected (Settings > Stream), set **On YouTube** to **Private** and press
   **YouTube**.

You should see: a progress bar, then "Uploaded to YouTube" with the link, **Open** and **Copy**.
The video is in YouTube Studio as a Short, private. Without YouTube connected, the button offers
**Connect YouTube** and opens the YouTube destination's settings.

6. Press **TikTok** (or Instagram, or Facebook).

You should see: the file shown, the site's upload page opens, and pasting gives the title and
tags as hashtags.

7. Press **Open in editor**.

You should see: the short in the montage editor, with the same clips, intro, outro and framing.

**5.4h A logo or layout on a short**
1. Press **Make a short** on a clip, then **Edit template**. Set **Overlay** to **Corner logo** and
   pick a picture for **Logo** (an animated GIF works too).

You should see: your logo in the preview, popping in when you play from the start.

2. Try **Logo reveal**, **Name bar** and **Frame**, and change the corner, size, color and
   **Animation**. Switch between **Over the clip** and **Over the whole short** with an intro set.

You should see: the preview follows each change. **None** keeps it still, and **Repeat** plays it
again every few seconds.

3. Press **Save** and play the file.

You should see: the overlay looks and moves the same as in the preview.

4. Press **Customize**, pick a folder, change some text in the copied `index.html`, then open
   **Make a short** again.

You should see: the short uses your copy, with your change.

5. Rename that folder and press **Save**.

You should see: a message that the page is missing, and **Export without overlay**, which makes the
short without it.

6. Start a recording and press **Save** on a short.

You should see: the progress line says "slower while you're live", and the recording stays smooth.

**5.4i Fullscreen clips**
1. Play a clip and press **F**. Try the button beside the volume and a double-click on the picture too.

You should see: the clip fills the screen and keeps playing, and the controls and pointer hide after
a moment. Listen as well: the sound should stay in step with the picture.

2. Move the mouse, drag the seek bar, then press **Esc**.

You should see: the controls come back, and Esc returns the window to the size and place it had.

3. Select a clip with many audio tracks and make the window as small as it goes.

You should see: every track under **Hear**, on several lines, and a seek bar you can still drag.

**5.4j Deleting and renaming**
1. Delete a clip you don't need, then trim another with **Replace**.

You should see: messages that say the file, or the original, is in the Recycle Bin, and both are there.

2. Restore the deleted clip's files from the Recycle Bin and open **Clips** again.

You should see: the clip is back with its title and tags.

3. Type a new title for one clip and click another without pressing Enter.

You should see: the first clip has the new title and the second keeps its own. **Space** plays the second.

**5.4k Trimming with the keyboard**
1. Play a clip. Press **I** where it should start and **O** where it should end.
2. Do the same in fullscreen (**F**), then leave with **Esc** and press **Save as new clip**.

You should see: the trim controls right under the player, a line under the seek bar marking the part
you keep, the player looping it, and a new clip with just that part.

**5.4l Search and sort**
1. In **Clips**, press **Ctrl+F** and type a game's name and an event or tag, such as "valorant ace".
2. Press **Clear filters**, then try each choice in **Sort**.
3. Pick a different order in the **Recordings** tab, then restart Clutch and look at both tabs.
4. Play a clip and search for something that doesn't match it.

You should see: only the clips where every word matches, with a line such as "3 of 40 clips"; titles
with numbers in counting order ("Clip 2" before "Clip 10"); each tab keeping its own order after the
restart; the hidden clip stopping and its details closing.

**5.5 Storage limit**
Set a low storage limit (e.g. 1 GB) and keep clipping.

You should see: the oldest automatic clips get deleted; favorites and your own clips stay.

---

## 5b. Music

**5b.1 Background music**
1. Add a **Music** source and pick a genre.
2. Use play/pause, **Previous**, **Next** and **Repeat**.
3. Click a track in the **Playlist** list. Play a few, then click one of the earlier ones.
4. Switch genres a few times.

You should see: music within a few seconds, the right genre after every switch (the old track
stops right away), and the credit (title, artist, license) for the playing track.

**5b.2 Credit on screen**
Add a **Text** source with **Read text from file**, and pick the music-….txt file from the folder
shown under the Music source's Skip button.

You should see: "Now playing: …" on screen, changing with every track.

**5b.3 Licenses**
Turn **Commercial-use licenses only** off and on.

You should see: with it on, every credit says CC BY, CC BY-SA or CC0 (never NC).

---

## 5c. Reactions

Clutch comes with no reaction pads, so bring a few short sounds, a picture or GIF, and a short
video (WebM or MP4).

**5c.1 Making pads**
1. Open Reactions (top bar, or **Ctrl+K** → "reactions") → **Edit reactions** (the pencil). The
   editor opens at the right side and the canvas stays visible.
2. Add pads three ways: **+**, **Add files…**, and by dropping files on the Clutch window.
3. Give a picture pad a place (click a spot on the small canvas), a size, a time on screen and
   each **Animation**. Make a second page and move a pad to it.
4. Undo a few changes with **Ctrl+Z** or the undo button.

You should see: one pad per file, the picture or video frame in the editor where it will appear,
and every change undone in order.

**5c.2 Playing them**
1. Click a sound pad, a picture pad, an MP4 video pad and a pad with both. Press one again
   while it plays, with each **Pressed while it plays** choice.
2. Record a minute while playing pads, with headphones on.
3. Make a pad **Only me** and one **The stream only**, and play both while recording.
4. Click **Stop all** while several are playing.

You should see: pictures and videos over everything in every scene, smooth animations, and a
**Reactions** knob in the mixer (**Soundboard** in setups made before 0.13.1). An MP4 shows
on the canvas (the first press after adding it may say it is still being prepared). In the
recording you hear "the stream" pads but not "Only me"; in your headphones you hear "Only me"
but not "The stream only". Stop all ends everything at once.

**5c.3 Hotkeys, deck and sharing**
1. Give a pad a hotkey and press it while a game has focus.
2. Go live (or record) and play pads from the Live deck.
3. **Share…** your reactions, then **Import…** the file on another PC or into another setup.
4. With two canvases (2.5), untick one under the pad's canvases.

You should see: the hotkey plays the pad, the deck shows your pads, the import brings every page
with its sounds and pictures, and the visual only shows on the ticked canvas.

**5c.4 Every setup, or just one**
1. Make a pad in one setup, then open another setup.
2. In the second setup, make a page and turn on **Only in this setup**. Switch back and forth.
3. Updating from 0.13.0 with pads in two setups: open Reactions after the update.

You should see: the pad is in both setups; the "only" page shows only in the setup it was made
in; after updating, the pads of every setup are there, with same-named pages merged.

---

## 6. Montages

**6.1 Auto-montage**
1. Open **Montages**, pick some clips and/or a recording's highlights.
2. Add music (optional), choose a length (e.g. 60 s), format (16:9, 9:16, 1:1) and order.
3. Build it, preview it, then export.

You should see: cuts that land on the music's beats, and an exported video that plays everywhere
(phone, Discord, YouTube). When the export finishes, your file manager opens with the file
selected, and a message says where it was saved.

**6.1b Finding clips for a montage**
1. **New montage**. Press Ctrl+F and search for a game or an event, then pick a clip.
2. Search for something else. Click a clip, then Shift+click one further down.
3. Turn on **Picked only**, then press **Clear picks**.
4. On the Clips page, select a few clips and press **Make a montage**.

You should see: earlier picks stay in when the search changes, and the header counts them with
their total length. Shift+click picks everything in between. **Picked only** lists just your picks,
and it is already on in step 4.

**6.1c Adding clips to a montage you've made**
1. Open a montage, select a clip in the middle and press **A** (or click **Add clips…**).
2. Pick two clips and add them after the selected clip. Then press **Ctrl+Z**.
3. Open it again and press **Back** without adding anything.

You should see: clips already used are marked **In montage**; the new clips land where you chose,
between the intro and the outro; one undo takes both out; **Back** changes nothing.

**6.2 Editing a montage**
Trim segments, reorder them, relink a missing file, and export again.

**6.3 Intro and outro**
1. Make two short videos to use as an intro and an outro (a few seconds each, with sound).
2. **New montage**, pick some clips, then on **Music and style** choose them under **Intro** and
   **Outro**. Add music and an opening title, and create the montage.

You should see: the intro first and the outro last on the timeline, with **Intro** and
**Outro** badges; both play whole; the cuts between them still land on the beat; the title
starts after the intro.

3. Try to drag a clip past the outro, drag the intro somewhere else, and press **S** on the
   intro.

You should see: the clip lands just before the outro; the intro stays first; the intro doesn't
split.

4. Click an empty part of the timeline. In the **Montage** panel, remove the outro, then add
   it back with **Add outro.mp4** (your file's name), then **Replace…** the intro. Undo each with
   **Ctrl+Z**.
5. Start another **New montage**.

You should see: the intro and outro are already chosen, and the montage you edited in step 4
didn't change them.

**6.4 Framing a vertical short**
1. Make a montage from 16:9 clips with **Format** 9:16 and **Framing** Frosted.

You should see: each clip whole across the middle, with a blurred, darker copy of it above and
below (no black bars), in the preview and in the exported file.

2. Select a clip and set its **Framing** to **Zoom to fill**, move the **Show** slider; then
   **Fit**; then **Custom**, drag the picture around the preview, scroll over it to resize, and
   click **Center**.

You should see: only that clip changes; Zoom to fill fills the frame with the part you picked;
Fit has black bars; Custom follows the mouse in every direction, with the blurred copy behind.

3. In the **Montage** panel change **Size** to 720p and the frame rate to 30 fps, and export
   with **Same as the montage (720 × 1280 · 30 fps)**.

You should see: a 720 × 1280, 30 fps file that looks like the preview.

4. Open a montage made with an earlier Clutch.

You should see: it looks as it did before (its clips zoomed to fill, showing the same part).

5. Upload one of these shorts to YouTube Shorts or TikTok and check it plays and fills the
   screen.

---

## 7. Going live

**7.1 Go live on one platform**
1. Click **Go Live**, pick Twitch, YouTube, Kick, Facebook Live, Rumble or TikTok.
2. Use **Where do I find it?** to get your stream key and paste it.
3. Go live for a few minutes, then stop.

You should see: the stream on the platform in good quality; no "dropped frames" or network
alerts on a good connection.

The first time, the Go Live box also says "Checking your upload speed…" under the key for a few
seconds, then shows the bitrate it picked for your upload.

**7.2 Several platforms at once**
1. In the menu next to Go Live, **Add platform**.
2. Go live on both.
3. While live, stop and restart just one of them.

You should see: the other platform keeps streaming without a hiccup.

**7.3 Advanced**
In **More options**, try a custom server, or your own encoder and bitrate.

**7.4 Bad network**
While live, briefly disconnect Wi-Fi/Ethernet (~10 s), then reconnect.

You should see: a clear warning, then Clutch reconnects on its own. If the network stays too slow,
the warning offers a lower bitrate ("Use … kbps") for the next time you go live.

**7.5 Stream keys are remembered**
Close and reopen Clutch.

You should see: you don't have to paste your key again.

**7.6 Title and category for each setup**
Connect Twitch, Kick or YouTube in Settings → Stream, and have two setups (one per game).
1. In the first setup, click **Go Live**, enter a title and category (and a YouTube description),
   and go live for a minute, then stop.
2. Switch to the second setup. Open the **Destinations** button next to Go Live, click **Stream
   details**, enter other details and click **Save**.
3. Click **Go Live** in the second setup, check the details, then **Cancel**.
4. Switch back to the first setup and click **Go Live** again.
5. Turn off **Ask before going live** and go live with a hotkey in each setup.
6. Rename a setup and open Stream details again.

You should see: Save closes the window without changing anything on the platforms; each setup
shows its own details every time, even when your channel still shows the other game; YouTube
Studio's waiting broadcast takes the setup's title and description; a hotkey go-live uses the
setup's details; a renamed setup keeps them.

**7.6b Several sets of details in one setup**
1. Open **Stream details** (Destinations button next to Go Live). Your saved details show as
   "Default" in the **Details** list.
2. Click **Save as new**, name it "Ranked", change the title and click **Save**.
3. Open Stream details again and switch **Details** between "Default" and "Ranked".
4. Try **Save as new** with the name "default", then with no name.
5. Rename "Ranked", restart Clutch, and open Stream details again. Then delete it.
6. While live: open **Edit details**, pick the other set and click **Save**.

You should see: each set keeps its own title; the taken and empty names are refused; the renamed
set and your choice are still there after the restart; Delete is greyed out when one set is left;
while live, the title changes on the platforms without the stream reconnecting.

**7.6c YouTube details in a setup that never streamed to YouTube**
With YouTube and Kick or Twitch connected, and a second setup that has saved Kick or Twitch
details but has never gone live on YouTube:
1. Open **Stream details** in that setup.

You should see: every field with its name above it; YouTube's title is the setup's own Kick or
Twitch title with an empty description, not the title of your last YouTube stream; the platform
name shown once per card; all platforms fit without a small scrolling box.

**7.6d Long and refused YouTube titles**
1. With YouTube connected, click **Go Live** and paste a title of two lines into the YouTube
   card, then a title over 100 characters, then one with `<3` in it. Click **Go Live** in the
   window after each one; close the window instead of going live once a title is accepted.

You should see: a long title wraps onto more lines inside the box; the two lines become one line
with a space; over 100 characters says "The YouTube title is … characters long; YouTube allows
100"; `<` says "YouTube titles can't contain < or >". Text boxes and menus have clear outlines.

**7.6e Wrong YouTube stream key in the Go Live window**
1. With YouTube connected, open **Settings → Stream** and change the YouTube key to a made-up one.
2. Click **Go Live** (unlisted is fine), then **Go Live** in the window.
3. Click **Get stream key and try again**.

You should see: "This stream key isn't one of your YouTube streams. Get stream key fetches the
right one from your account", with the **Get stream key and try again** button; clicking it fills
in your real key and goes live.

**7.6f YouTube left out instead of going live on defaults**
1. Turn **Ask before going live** off, set a made-up YouTube key as in 7.6e, and have Kick or
   Twitch enabled too (unlisted or a test channel is fine).
2. Click **Go Live**, then end the stream after a few seconds.

You should see: Kick or Twitch goes live; YouTube doesn't, and a message says "YouTube left out:
…" with what went wrong. Put your real key back afterwards.

**7.6g Vertical stream to YouTube**
1. Point your YouTube destination at a 9:16 canvas (**Settings → Stream → Canvas**), with no
   vertical feed added.
2. Open **Stream details**.

You should see: a note on the YouTube card asking you to check that **Vertical canvas** is Off in
YouTube Studio, with **Open YouTube Studio**. Pointing it back at a 16:9 canvas removes the note.

**7.6h YouTube thumbnail**
1. With your YouTube account connected, open **Stream details** (or the Go live window) and, on
   the YouTube card, click **Choose image…** and pick a JPEG or PNG. Then try **Use the canvas
   now**.
2. Go live on an unlisted broadcast and open it on YouTube.

You should see: the picture on the card, then on the YouTube watch page as the thumbnail. On a
channel without intermediate features, Clutch says the thumbnail wasn't set and why, and the
stream still starts.

**7.7 Sign in from the Go Live box**
1. With no account connected, click **Go Live** and pick Twitch (then YouTube, then Kick).
2. Click **Sign in with Twitch** and sign in in the browser.
3. Open the Go Live box again.

You should see: the sign-in opens over the Go Live box, the stream key fills in after you sign
in, and the button then reads "Use my Twitch account (your name)".

**7.8 Go live anyway?**
1. Mute your mic, then click **Go Live** and go through the box.
2. **Fix it**, unmute, and try again. Then unplug your webcam and click Go Live.

You should see: "Go live anyway?" lists what's wrong (muted mic, no mic, a source that isn't
working); Fix it goes back without going live; with nothing wrong, nothing is asked.

**7.9 Wrong key or server**
1. Go live on Twitch with a made-up stream key.
2. Then with a server address that doesn't exist (**More options** → custom server).

You should see: within a few seconds, a plain message instead of "Reconnecting" for minutes: "The
server refused the stream. The stream key is probably wrong or expired…" for the key, "Couldn't
find the server…" for the address.

**7.10 Rumble**
1. Settings → **Stream** → **Add destination**, choose **Rumble**. Use **Open Rumble's static key
   page**, attach a live stream template there, and paste the static key.
2. Click **Get the link**, and connect your Live Stream API link.
3. Go live and write in your Rumble chat from another account or your phone. Then end the stream.

You should see: the stream starts on Rumble by itself; chat and viewers in Clutch; the message box
says **Reply on Rumble**; after ending, a note with **Open Rumble**, because Rumble keeps the stream
open until you end it there.

**7.11 Facebook Live**
1. Add a **Facebook Live** destination and follow its steps to the persistent stream key.
2. Go live, stop, and go live again with the same key.

You should see: both streams on Facebook with the one key. The chat panel says Clutch can't read
chat there. This hasn't been tried with a real account yet, so please tell us how it went.

**7.12 TikTok** (only if TikTok gives your account a stream key)
1. Add a **TikTok** destination and paste the server and key from TikTok's LIVE Producer.
2. Click **Add a vertical canvas** and go live.
3. Go live again later, with the old key and then with a new one.

You should see: an upright picture without black bars; the Go live window showing the server and
key each time; a refused old key explained, with **Paste new key**. This hasn't been tried with a
real account yet: tell us whether your key changed between streams.

---

## 8. While you're live

**8.1 Live deck**
While live, use the Live deck: switch scenes (F1–F9), adjust sound with the knobs, open a
source's sound settings from its name, and go **Back to the live controls**.

**8.1b Safe controls while live**
1. Watch the on-air badge while going live, and while your network drops for a few seconds.
2. Click **End stream** once and wait; then click it twice. Do the same with Record's stop, and
   with your stop hotkeys.
3. Click the **MIC ON** pill. Scroll over a knob with and without **Ctrl**.
4. With more than nine scenes, use **Shift+F1**. Click **Set game hotkeys…**.
5. Unplug a webcam that's in the live scene, then click the warning on the deck.
6. Make the window narrow.

You should see: the badge reads CONNECTING, LIVE, then RECONNECTING with the attempt; one click
never ends the stream or the recording; the pill mutes every mic; the wheel changes a volume only
with Ctrl; Set game hotkeys opens Automation with a macro per scene; the warning names the webcam
and opens Edit layout with it selected; in a narrow window the badge, mic pill and End stream stay
whole.

**8.1c Sounds for problems**
1. In Settings → Audio, under **While you're live**, press Play on each sound and set the volume.
2. Go live to an unlisted stream or a test channel for at least 20 seconds, then turn your internet
   off for a few seconds and on again.
3. Turn on **Microphone left muted** and mute your mic for more than 30 seconds while live.
4. End the stream.

You should hear: one sound when the connection drops and one when it is back, one for the muted mic,
and nothing when you end the stream. Watch the stream's recording: none of them should be in it,
unless Settings → Audio said Desktop Audio would pick them up.

**8.2 Studio mode and transitions**
1. Turn on studio mode: you get a Preview next to the Program.
2. Change the Preview's scene, then send it with **Transition**, **Cut** or **Fade**.
3. Try every transition type: Fade, Fade to color, Slide, Swipe, Wipe, **Stinger** (a video
   file), and Custom shader. Change direction, color and duration.

You should see: smooth transitions; sound from both scenes blends during the switch.

**8.2e Moving items between scenes**
1. Put your webcam in two scenes at different places and sizes, with a **Rounded** mask and a
   border in one and a **Circle** mask in the other (2.5g).
2. In the transition settings, turn on **Move matching items**, then switch between the two
   scenes with Fade and with Slide, while streaming and recording if you can.
3. Try **Spring**, **Linear** and **Curved path**.
4. Give an overlay that's in only one scene a **Hide** animation (2.5h) and switch away from it.

You should see: one webcam gliding to its new place (not two fading), its shape changing smoothly
from rounded to round with the border following the edge, the card under the scenes saying
**Items move**, and the overlay playing its animation while the rest of the scene fades; the same
in the recording and the stream.

**8.2f Fading the sound**
1. Put a music source (a media file or Music) in Starting Soon and a different one in Be Right
   Back; keep your mic and desktop audio as they are.
2. In the transition settings, turn on **Fade the sound**. Switch Starting Soon → Live → Be Right
   Back with a Fade, then with **Cut**, then with a stinger if you have one. Try **Own** with 2000 ms.
3. Put the same music in two scenes and switch between them.
4. Mute the Be Right Back music and switch to it.

You should see: the old music fading out (heard for a moment after a Cut) and the new one fading
in, on the stream and the recording; the same music in both scenes playing on without a dip;
your mic never fading; the muted music staying silent and still muted afterwards.

**8.2a Studio mode in the Live deck**
1. While live, click **Studio mode** in the Live deck's header.
2. Pick a scene with its button (or F1–F9), then click **Transition**; pick another and **Cut**.
3. With two canvases live (for example 1080p to Twitch and 1440p to YouTube), use the canvas
   buttons in the header to switch which one the deck shows, and send a scene live.

You should see: Preview and Live side by side; scene buttons change only the Preview until you
send it; every canvas that switches together changes at the same moment, on every stream.

**8.2c A canvas per destination**
With two canvases and two or more destinations, open **Go live** and set a different canvas for
one destination. Go live, then open Go live again next time.

You should see: each stream at its own canvas size, and the same choices the next time.

**8.2b Stream key from your account**
In Settings → Stream, on a connected destination, click **Get stream key** (YouTube, Twitch, Kick).

You should see: the server and key filled in; Go Live works with them.

**8.2d Sign in from another browser**
1. Disconnect YouTube or Kick in Settings → Stream, then click **Copy link** instead of Connect.
2. Paste the link into a browser that isn't your default one and sign in there.

You should see: "Sign-in link copied", no browser opening by itself, and the account connected
once you sign in. While a connect is waiting, Copy link next to Open page copies the same page.

**8.2c Is YouTube live?**
1. In YouTube Studio, turn **auto-start** off for your stream, then Go Live in Clutch.
2. Watch the YouTube line in the Live deck, and the message with **Start broadcast**.
3. Try again with auto-start on.

You should see: "Waiting for you to start the broadcast" then, after Start broadcast, "Live on
YouTube"; with auto-start on, "YouTube is starting your broadcast" then live.

**8.3 Chat in one place**
1. In Settings → Stream, connect Twitch, YouTube and Kick on their destinations (Twitch and
   YouTube again if you connected them before).
2. Go live and look at the chat on the right of the Live deck.
3. Have a friend write in each platform's chat.
4. Reply with **Send to: All platforms**, then to just one platform.
5. Scroll up while messages arrive, then use **New messages**.
6. Open **Pages** → a platform, then **Back to chat**.

You should see: every platform's messages in one list with its badge; your replies appear on
each platform as you; the list stays put while you read and jumps down on New messages; a
platform that can't send says why.

**8.3a Chat only while streaming**
1. Look at the sidebar.
2. End the stream and wait a few seconds.

You should see: no Chat page in the sidebar (Studio, Clips, Montages, Automation, Settings);
after the stream ends, Clutch stops reading chat (Task Manager shows the chat pages' browser
processes going away).

**8.3b Follows, subs and other events**
1. Have a friend follow you (Twitch and Kick), or gift a sub, cheer, or send a Super Chat.
2. Click the speaker button in the chat header, and repeat.

You should see: a highlighted line like "ali followed" with the platform badge and a sound for
that kind of event; no sound after turning it off (still off after restarting Clutch).

**8.3c Event sounds**
Open Settings → **Audio**. Press play next to each kind, choose your own file for one, then
clear it again.

You should see: a different sound per kind, heard only by you; your file plays for its kind.

**8.3d Alerts on stream**
1. Add an **Alerts** source to your scene.
2. In its settings, pick each kind under **Alert** and press **Test**.
3. Press Test on several kinds quickly. Copy the source (Ctrl+C) into another scene (Ctrl+V).

You should see: the alert with a sample name and its sound, one at a time, on a transparent
background; each kind with its own animation and the text on its banner; its sound on the Alerts
knob in the mixer; the same alerts in the other scene. With a friend following or subscribing
while you're live, the alert shows their name.

**8.3e Chat on stream**
1. Add a **Chat overlay** source to your scene. Off air, press **Test** in its settings a few
   times.
2. Go live. Have friends write on each platform; delete one message as a moderator.
3. Change the style, lines and fade time in its settings.

You should see: off air, Test adds sample lines (Twitch with an emote, YouTube, Kick and a
follow) in the chosen style; live, messages with emotes on the canvas, the last few shown as soon
as the source is added, the deleted message gone from it, and setting changes applied right away.

**8.3f Channel numbers**
1. With your accounts connected, open Automation → **Variables**.
2. Put `{followers.twitch}` or `{subscribers.youtube}` and `{latest.follower}` in a text source.
3. Go live and have someone follow or subscribe.

You should see: channel rows (viewers, followers, subscribers, likes, latest, session) with the
time each was updated; the text source showing the numbers; the follower name and session counts
changing when the follow comes in. Trying to name your own variable `viewers.total` is refused.

**8.3g YouTube's daily limit**
1. With YouTube connected and Clutch not streaming, open Settings → Stream → your YouTube
   destination. Look at the line under the account, leave Clutch open for 10 minutes, and look
   again. Also open **Chat** in the sidebar and read the line about YouTube.
2. Go live on YouTube (unlisted is fine). Have someone write in the chat, then stay quiet for a
   minute, then write again.
3. End the stream and look at the line in Settings → Stream again.
4. Next to **Connect YouTube**, click **YouTube Terms of Service**, **Google Privacy Policy** and
   **Clutch privacy policy**.

You should see: the usage line doesn't grow while you aren't streaming; the YouTube chat says it
appears when you go live on YouTube; while live, messages arrive within a few seconds in a busy
chat and within about 40 seconds after a quiet minute, with none missing; after the stream the
line shows the units used (roughly 1,000 to 1,500 for an hour with chat); each link opens its
page in your browser.

**8.3h Your own Google project (advanced)**
1. Follow "Your own Google project" on the website's streaming page to make a project and a
   Desktop-app client.
2. In Settings → Stream → your YouTube destination, turn on **Use my own Google project** and
   paste the client ID and secret.
3. Click **Connect YouTube**; on Google's "hasn't verified this app" page click **Advanced** and
   continue.
4. Go live on YouTube and check chat and the viewer count. Then turn the option off.

You should see: if YouTube was already connected, Clutch asks you to connect again once both
fields are filled; sign-in works with your project's name on Google's page; chat and viewers work
while live, and the calls show in your project's YouTube Data API page in Google Cloud; turning
the option off asks you to connect YouTube again.

**8.4 Viewer count**
Connect your Twitch/YouTube account (Settings → Stream). While live, click the viewer count in
the top bar.

You should see: total viewers, and a per-platform breakdown.

**8.5 Share your stream**
1. Fill in **Channel** on your Twitch and Kick destinations (Settings → Stream). If you can, use a
   Kick channel whose name has an underscore (`Some_Name`).
2. Go live to two platforms, then click **Share** in the Live deck.
3. Copy each link and open it in a browser. Click **Copy message** and paste it somewhere.
4. Try **Post on** X, Bluesky, Reddit and WhatsApp (you don't have to send anything).
5. Change the message in Settings → Stream → **Sharing**, using `{title}`, `{category}` and
   `{twitch}`, and open Share again.

You should see: one working link per platform (on YouTube, the broadcast's watch page; on Kick,
a hyphen where the name has an underscore, `kick.com/some-name`), the message with your title and links, each site opening with it filled in, and your own message
next time. Before going live, Share says it only works while live.

**8.5b Discord announcements**
1. In Discord, make a webhook for a test channel (Server Settings → Integrations → Webhooks →
   New Webhook → Copy Webhook URL).
2. Paste it in Settings → Stream → **Sharing**, name it and click **Add**, then **Send test**.
3. Leave **Post when I go live** on and go live. End the stream and go live again within a few
   minutes.
4. Try a wrong address, and delete the webhook in Discord, then press Send test.

You should see: the test post in the channel; one post when the stream goes live (on YouTube,
once the broadcast has started), and none for the quick restart; a clear message for the wrong
address and for the deleted webhook. With **@everyone** on, the post pings the channel.

---

## 9. Automation

**9.1 Macro with a hotkey**
1. Open **Automation** in the sidebar (or the lightning button in the top bar).
2. Create a macro: e.g. "switch to BRB scene" + "mute mic", triggered by a hotkey.
3. Press the hotkey while a game is in front.

You should see: the macro runs, and Ctrl+Z in Clutch undoes what it did.

**9.1b Macros in every setup**
1. With two setups, make a new macro that switches to a scene both setups have (e.g. "BRB").
2. Open the other setup and run it. Then make one that uses a scene only one setup has.
3. Turn on **Only in this setup** for a macro and switch setups.

You should see: the macro in both setups, switching to that setup's own BRB scene; the
one-setup macro showing "Needs scene …" in the other setup; the setup-only macro shown only in
its setup. Macros you had before 0.14 stay in their setup.

**9.2 Other triggers**
Try: a window coming to the front (e.g. your game's name), every N seconds, a scene going live,
recording/stream starting or stopping. Add a **Wait** step and a **Save clip** step.

**9.3 If / Otherwise and Next option**
1. Make a choice variable `game` with options like Apex and PUBG (Automation → **Variables**).
2. Make a macro triggered by **Variable changes** on `game`: an **If** `game` is Apex that sets
   the accent color and switches scene, and **Otherwise** steps that set a different color.
3. Make a hotkey macro with a **Next option** step on `game`. Press the hotkey a few times.
4. Make a macro on **Countdown ends** that switches from Starting Soon to Live, and start a short
   countdown.

You should see: each press moving `game` to the next option and wrapping around; the If macro
following with the right color and scene; the countdown macro switching scenes when it reaches
zero. Macros you made before 0.15 still run as they did.

**9.4 Stream event trigger**
1. Make a macro with a **Stream event** trigger: **Follow** on any platform, with a step that sets
   a text to `Thanks {event.name}`. Make another on **Bits** with **At least** 100.
2. Go live and have someone follow, then cheer less and more than 100 bits.

You should see: the first macro running on the follow with the follower's name, and the bits
macro running only for 100 or more.

---

## 10. Virtual camera

1. Click the camera button in the top bar (Windows may ask for permission once).
2. In Discord, Zoom, Teams or Google Meet, pick **Clutch Virtual Camera** as your camera.
3. Choose which canvas it shows in Settings → Virtual camera.

You should see: your Clutch scene as your webcam in the call, smooth and not mirrored wrongly.
Works on Windows 10 as well as Windows 11.

Linux: needs `v4l2loopback` first (`sudo modprobe v4l2loopback card_label="Clutch" exclusive_caps=1`).

---

## 11. Stats and health

1. While recording or live, click the stats in the status bar at the bottom of the window.
2. Push your PC: run a heavy game, or set a very high bitrate.

You should see: live numbers and 5-minute graphs, and plain-language alerts (rendering lag,
encoder overload, network trouble, high CPU/GPU, low disk, audio dropouts) with advice that
makes sense. Alerts should go away once things calm down. The **Video thread** table shows how
long each step of a frame takes.

**11.1 Dialogs on a short window**
1. In Settings, set the zoom to 200% (or text size to Largest), and make the window short.
2. Open the Go live window, Stats, Add a source, a Shader dialog with long code, and Share.
3. Scroll with the wheel over the middle of each.

You should see: the title stays at the top and the buttons (Go Live, Save, Done, Apply) stay at
the bottom; only the part between them scrolls, and all of it can be reached, including the end
of long shader code.

---

## 12. Remote control (Stream Deck, Touch Portal, Streamer.bot)

1. Settings → **Remote control**: turn it on, note the address and password.
2. Connect your Stream Deck / Touch Portal / Streamer.bot using its obs-websocket v5 plugin.
3. Switch scenes, start/stop recording, and run a macro from it.
4. Add a hotkey button for a soundboard pad ("Soundboard: …").

**12.2 AI assistants** (if you use Claude, Cursor or another assistant with MCP)
1. Settings → **Remote control** → turn on **AI assistants**, click **Copy connection** and paste
   it into your assistant's MCP settings (or **Copy as command**, if it only starts programs).
2. Ask it what's going on in Clutch, to switch scenes, mute your mic, save a clip and play a
   soundboard pad.
3. Ask it to go live or stop a recording, then tick **Allow going live and stopping outputs** and
   ask again.
4. Ask it to make a new setup from a stream template with your channel name and topic, to change
   the game variable, and to write a macro.

You should see: **AI assistant connected** in the status bar, sensible answers, every change
right in Clutch, and going live refused until you allow it. Tell us which assistant you used and
anything it got wrong.

**12.2b More for AI assistants**
1. While live, ask your assistant how many people are watching and what chat said lately.
2. Ask it to list your recent recordings, and to reload all your page sources.
3. Ask it to back up your settings as "test", then to restore "test" (tick **Allow going live and
   stopping outputs** first).
4. Ask it to turn on **Fade the sound** for the transition.

You should see: viewer numbers and chat lines matching the Live deck; recordings with their
markers; pages reloading; the backup in Settings → Updates, a "Before restoring test" backup
after the restore, and the restore refused until you allow it.

---

## 13. Everyday use

These are the bugs that matter most, so please keep an eye out all the time:

- **Crashes or freezes**, especially when plugging in/unplugging a webcam, mic, headset or
  monitor while Clutch is open.
- **Sleep / lock**: put your PC to sleep with Clutch open, wake it up, keep using Clutch.
- **Light and dark mode**: switch your system theme; everything should stay readable.
- **Text size**: Settings → Appearance → **Text size**. Try **Larger** and look at every page and
  window (deck, mixer, inspector, Settings, Clips, Montage, Automation): no text should be cut off
  or overlap. Is the grey hint text easy to read now?
- **Interface zoom**: Settings → Appearance → **Interface zoom**, or **Ctrl+Shift+=** and
  **Ctrl+Shift+-**. Try 150% and 200% (on a 4K screen if you have one), with **Largest** text too,
  and move the window to another monitor. Nothing should be cut off, and dialogs taller than the
  window should scroll.
- **Small windows and scaling**: shrink the window, try 125%/150% display scaling.
- **Switching setups**: switch between two setups that show web pages (alerts, chat, a template
  page), especially a setup and its **Duplicate**. The pages should show right away, not stay black.
- **Keyboard only**: Tab through the app; can you reach everything? Buttons and switches should
  show a focus ring and act on Enter or Space.
- **Settings page**: Settings opens as a page beside the sidebar. **Esc** or **Done** should take
  you back where you were; while live, the strip at the top should take you back to the deck.
- **Performance**: does your game run noticeably worse with Clutch open? Tell us your FPS with
  and without Clutch.
- **Words**: any text that's unclear, wrong or misspelled.

---

## Linux: what's different

- Screen and window capture use your desktop's picker; Clutch remembers your choice
  (**Choose again…** in the source settings).
- **Game capture isn't available**; use window or display capture.
- Global hotkeys go through your desktop's shortcut settings (KDE, GNOME 48+) and your desktop
  may ask once. Elsewhere they only work while Clutch is in front.
- The "window comes to the front" trigger works only on X11.
- Stream keys are kept in your keyring (GNOME Keyring, KWallet). Without one, a key lasts until
  Clutch closes.

When reporting a Linux bug, please include your distro, desktop (GNOME/KDE/…), and whether
you're on Wayland or X11.
