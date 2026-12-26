# Changelog

## [Unreleased]

## [1.10.2] - 2026-12-26
- Fix Space bar previews of MKV, WebM and other formats often opening paused; they now start playing every time, full-screen previews included
- Show the full control bar when previewing portrait videos, and keep it when the preview is resized

## [1.10.1] - 2026-11-24
- Give the player's control bar a frosted look like QuickTime's, narrower on wide windows, with a white timeline

## [1.10.0] - 2026-10-28
- Add Show Library (⇧⌘L) to the File menu, to bring back the library window after closing it or after opening a single video from Finder
- Pressing play after a video has finished starts it again from the beginning

## [1.9.3] - 2026-10-18
- Stop showing the time toast when skipping forward or back; the picture moving is enough

## [1.9.2] - 2026-10-12
- Simplify Finder's thumbnail preview to a centered play/pause button, preserving Quick Look's controls
- Prevent Search from receiving focus when closing the sidebar

## [1.9.1] - 2026-10-11
- Dragging along the seek bar pauses the video and shows the frame under the pointer as it moves, in Owl and in Finder previews; letting go picks up where it was dragged to, playing again if it was playing before
- Keep Finder's preview column and Preview pane paused until asked to play; only the Space bar preview starts playing as it opens

## [1.9.0] - 2026-10-11
- Sync Metadata is now on by default, so a new library shows titles and artwork from The Movie Database straight away; this sends video file names to TMDB, and it can be switched off from the Options menu; anyone who already set it keeps their choice
- Remove window tabs: every video opens in a window of its own, and Show Tab Bar and Show All Tabs are gone from the View menu
- In full screen, show the folder's name and item count in the toolbar instead of hidden behind it, and let the sidebar run up to the top of the screen without a band of its own
- Open subfolders and go back without an animation, and keep the folder's name beside the Back button instead of sliding in from the left
- Give the Add Folder button the same Liquid Glass circle as the sidebar toggle beside it
- Move the drag-a-folder hint under the Add Folder button on the empty library screen
- Start Finder previews playing as soon as they open, with QuickTime's glass control bar

## [1.8.0] - 2026-10-11
- Preview videos in Finder with the Space bar, MKV and WebM included: a QuickTime-style player sized to the video, with play/pause, seeking and volume in a bar that fades away while it plays; click the picture to play or pause
- Show a frame from the video as its icon in Finder, for every format Owl plays

## [1.7.1] - 2026-10-07
- Fix the Back button in a subfolder doing nothing when clicked, which left no way back out; ⌘[ now goes back too
- Fix the folder's name disappearing from the top of the browser while the sidebar is hidden

## [1.7.0] - 2026-10-07
- A new app icon: a golden-eyed owl
- Search the folder being browsed from the field in the toolbar, or with ⌘F: every word typed has to match the file's name or its title from The Movie Database, ignoring case and accents
- Sort the browser by Name, Date Added or Recently Watched from the sort button in the toolbar; folders stay ahead of videos, and a folder counts as watched when anything inside it was
- Take a screenshot with S, or Playback ▸ Take Screenshot (⌥S): the frame is saved as a PNG at the video's own size to the folder macOS keeps screenshots in, the Desktop unless another is chosen, and named for the video and the moment in it; Include Subtitles in Screenshots, in the same menu, says whether the subtitles are drawn on it

## [1.6.1] - 2026-10-06
- Fix library cards for widescreen videos, such as 2:1 series or scope films, spilling under the sidebar and past the window's edge

## [1.6.0] - 2026-10-06
- Play a video picked in the browser in a player window of its own, as the TV app does, sized to the video and leaving the browser free to look through; picking another video plays it in the same window, and closing the window stops it
- Name the video in the player window's title bar, and open the folder's other videos from a list button at the right of the controls rather than from the video's name
- Show the playback speed as a gauge whose needle leans with the speed, in place of the "1x" text in the controls
- Keep a player window on top of other windows with the pin at the right of its title bar
- Add Dual Subtitles: two tracks show at once, numbered ❶ and ❷ in the order they are picked, and later files pick a second subtitle in the same language again
- Open the subtitles in a panel over the picture rather than a menu, so it stays up while tracks are picked and Dual Subtitles is switched on
- Show folders in a grid only, and take the Grid/List switch out of the browser's toolbar
- Make the browser's thumbnails about a third larger
- Show a video's running time on its card in a pill of glass, which fills from the left as the video is watched and holds a check once it is; Mark as Watched moves to the card's right-click menu
- Title a matched episode's card with its series, number and title together, "Mad Men · S1E1 · Smoke Gets in Your Eyes"
- Name a subtitle file in the subtitle menu by what follows the video's own name, such as "chs&eng", and shorten long names in the player's menus
- Find subtitle files named for another release of the same episode or film, such as `Mad.Men.S01E01.….NOGRP.chs&eng.ass` beside `Mad Men.S01E01 - Smoke Gets in Your Eyes (… LION).mkv`, beside the video or in a Subs folder, and show one when nothing else is showing
- Show the license and credits in About Owl: Owl is GPLv3, with links to the license, the source code, and the open-source projects it is built on

## [1.5.0] - 2026-10-05
- Click the video's name in the player to see the folder's other videos and jump to one, with shuffle and repeat right there; they're no longer in the browser's … menu
- Move the timeline to the bottom of the player controls
- Draw the player controls, video list, notices and timeline preview in Liquid Glass
- Hide a single video window's title bar along with the player controls
- Hide the controls while paused too, as soon as the pointer leaves the window, and while Live Text is picking out text
- Fix single video windows that could be shrunk until the controls were cut off

## [1.4.0] - 2026-10-04
- Rework the player controls into two rows: the timeline across the top, play/pause with the time beside it, the video's name in the middle, and volume, audio, speed and subtitles on the right
- Choose the volume from a menu of levels, see the current speed on the speed button, and have every player menu open above its button
- Skip backward and forward by 10 seconds instead of 5
- Keep the player controls on screen while the pointer rests on them
- Remove the Continue Watching section from the sidebar; resume positions and watched marks are kept
- Remove the previous and next video buttons; the media keys and Now Playing still move through a folder, and a video still goes on to the next when it ends
- Add Live Text to a paused video: text in the picture, subtitles included, can be selected, copied, translated and looked up
- Add chapters: marks on the timeline where each begins, Next and Previous Chapter in the Playback menu and on Page Down and Page Up, and the chapter in the Now Playing panel
- Fix oversaturated colours on wide-gamut displays such as a MacBook Pro's: videos now match QuickTime's colours, and follow a window moved to another display
- Show what changed over the picture when the volume, speed or position is changed from the keyboard, the menu bar or the media keys, and press `O` to see where playback is
- Keep the Now Playing panel in step at every speed and after every seek, show the video's artwork there, and fix it reporting a paused video as playing

## [1.3.2] - 2026-09-26
- Open a single video's window at the video's own size, centred on the screen, as IINA does — no more jumping from the last window's size
- Smooth the picture's resizing while entering and leaving full screen

## [1.3.1] - 2026-09-26
- Fix a video window freezing partway into full screen with demanding videos such as 4K HDR
- Fix a video window getting a little smaller every time it leaves full screen

## [1.3.0] - 2026-09-11
- Add Continue Watching to the sidebar, with unfinished videos played from folders, one-click resume, grid and list layouts, and offline-file indicators
- Add File → Open Recent for standalone videos, reopening them in their own windows, with Clear Menu and preserved playback progress
- Add Play from Beginning, Mark as Watched, and Remove from Continue Watching actions, with undo for watched changes and removal while retaining playback progress
- Remember the browser's last page and nested folder, and keep the original folder's playback queue when resuming a video
- Preserve saved progress when a video is still loading or has no valid duration
- Keep the player’s slide-in animation responsive by attaching the video surface after the animation finishes, and avoid a crash when a detached OpenGL view is asked to draw
- Move the Add Folder button into the sidebar's toolbar beside the sidebar toggle, without it flashing next to the window title at launch
- Open a single video dropped on the window in a window of its own, listed afterwards under File → Open Recent
- Drop the dashed border and tint shown while dragging files over the window — the pointer's plus badge is the only cue now

## [1.2.8] - 2026-09-07
- Keep the picture smooth by drawing video on its own worker, so a stalled frame no longer holds up playback

## [1.2.7] - 2026-09-03
- Keep the app running at full speed during playback instead of being throttled in the background
- Fix the video picture sometimes staying stale after moving the window to another display or bringing it back from being hidden
- Freeze the picture and pause playback while the player closes, for a smoother closing animation

## [1.2.6] - 2026-09-01
- Fix the picture stuttering every few seconds while playing a video from a folder
- Drop the file name from over the picture in a window opened on a single video — its own title bar already names the file

## [1.2.5] - 2026-08-31
- Keep the Add Folder button in the window toolbar, so the sidebar toggle no longer jumps to a new spot before the sidebar starts to open or close

## [1.2.4] - 2026-08-31
- Move the Add Folder button to the window toolbar and refine the sidebar folder list layout
- Limit custom fullscreen transitions to when media is actively playing

## [1.2.3] - 2026-08-28
- Fix the watched checkbox in List view, which opened the video instead of marking it watched when clicked

## [1.2.2] - 2026-08-28
- Tidy up the fullscreen transition internally, with no change to how it looks or behaves

## [1.2.1] - 2026-08-28
- Hide the pointer along with the player controls in fullscreen, after the same pause of stillness; moving the mouse brings both back

## [1.2.0] - 2026-08-28
- Name the video over the top of the picture whenever the controls are up, so the window always says what is playing — it covers the title bar, and in full screen there is none
- Remember which subtitle track was chosen for each file — an embedded track, a sidecar file, or off — and restore it when the file is reopened
- Prefer the language of the last subtitle track chosen by hand on files never watched before, so the next episode opens on the right one; the preference is shown in the subtitle menu and can be turned off there
- Drop a subtitle file on the picture to attach it, or a video to play it
- Add keyboard shortcuts for subtitles: `Z` and `⇧Z` shift the delay, `J` steps through the tracks
- Add Subtitle Size to the subtitle menu, applying to every window
- Show a brief indicator over the picture for every subtitle change, not only the delay
- Name sidecar subtitle tracks after their file, so two beside the same video can be told apart
- Keep the player controls on screen while a menu over them is open, instead of hiding the button the open menu belongs to
- Add a Subtitles menu to the menu bar holding the subtitle adjustments — timing, size, and the next track — with `⌥Z`, `⇧⌥Z` and `⌥J` shown beside them
- Pare the player's subtitle button back to three things: Disabled, the file's tracks, and Load Subtitle…
- Drop the "Show Subtitles Automatically" item: whether a file you have never opened shows a subtitle now follows the last answer given to the subtitle button, since Disabled and that setting were always the same question asked twice

## [1.1.0] - 2026-08-28
- Resize the player window to match the video's aspect ratio, with smoother fullscreen transitions

## [1.0.2] - 2026-08-27
- Improve contrast and visibility of the video player controls and scrubber
- Adjust grid item size and subtitle font in the library browser for improved spacing and readability
- Remove redundant fullscreen player overlay toggle from controls
- Update playback speed menu icon to a gauge and remove hover tooltips in video list

## [1.0.1] - 2026-08-27
- Improve reliability of local installation and app replacement

## [1.0.0] - 2026-08-27
- Add optional metadata sync with TMDB, displaying matched titles, descriptions, and poster artwork
- Cache parsed video metadata and folder cover images across launches to speed up library loading
- Mark videos as watched or unwatched directly from the browser, with watched badges and progress indicators
- Adapt the user interface to follow macOS light and dark appearance modes
- Move playback options (shuffle, repeat) and layout picker to the window toolbar
- Add "Show in Finder" context menu action for library root folders
- Expand the video player to fill the window and automatically hide the toolbar during playback
- Automatically select and focus newly added folders in the sidebar

## [0.3.2] - 2026-08-11
- Add Increase/Decrease/Reset Subtitle Delay to the subtitle menu, with a HUD showing the current delay; the chosen delay is remembered per file and reapplied when it's reopened

## [0.3.1] - 2026-08-07
- Remove the "Owl" text from the main window's title bar
- Give video and folder rows in the browser the same height, and add a video icon to video entries

## [0.3.0] - 2026-08-07
- The app is now called Owl. It installs alongside an existing MVPlayer rather than replacing it, so remove the old app by hand; to keep your library and playback progress, move `~/Library/Application Support/MVPlayer` to `~/Library/Application Support/Owl`.
- Remove support for playing standalone audio files (mp3, flac, wav, etc.); only video containers are accepted now. Embedded audio-track selection for videos is unaffected.
- New app icon.
- Fix the folder list jumping on the first click while browsing inside a folder.

## [0.2.5] - 2026-08-06
- Enlarge the clickable area of the back button in the folder browser, making it easier to tap

## [0.2.4] - 2026-08-05
- The mouse cursor now hides automatically after a moment of inactivity in full screen, matching the playback controls

## [0.2.3] - 2026-08-05
- When leaving full screen, a click-to-return prompt now appears immediately instead of waiting for the screen transition to finish

## [0.2.2] - 2026-08-05
- Lower the minimum window width so the player can be resized narrower (480pt instead of 560pt)

## [0.2.1] - 2026-08-04
- The video list now automatically scrolls to keep the currently playing file in view
- Folders in the library root now show a folder icon
- The current folder's path moved from the sidebar into the status bar

## [0.2.0] - 2026-08-04
- Add support for playing audio files
- Automatically advance to the next file when playback ends naturally
- Restart the current video from the beginning instead of only skipping back within the first 3 seconds played
- Fix losing the highlighted selection when navigating back, and simplify the empty-state placeholder text

## [0.1.2] - 2026-08-04
- Fix Previous/Next sometimes not responding and losing the highlighted selection

## [0.1.1] - 2026-08-04
- Add playback speed control, with presets from 0.5x to 2x
- Repeat button in a single-video window now toggles repeat on/off directly,
  instead of cycling through an all/one distinction that didn't apply

## [0.1.0] - 2026-08-04
- First tagged release, distributed as a signed and notarized DMG on GitHub
  Releases with Sparkle auto-update
- Folder-based library with filesystem watching, plus single-file playback
  in its own window
- Playback progress kept per file and shared across windows
- Timeline scrubbing with hover frame previews, generated via AVFoundation,
  Homebrew ffmpeg, or mpv depending on the container
- Embedded subtitle and audio track selection, plus external subtitle loading
- Queue controls: previous, next, shuffle, repeat all, repeat one
- Full screen playback, Now Playing integration, and media-key/remote controls
- Broad local video support through a bundled libmpv/ffmpeg runtime, so the
  app runs without Homebrew installed
