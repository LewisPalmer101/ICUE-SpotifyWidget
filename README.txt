Lyric Stage 3.1.1

Install

lyric-stage-3.1.1.icuewidget  The widget to install in iCUE.
connect.html                  Open on your PC to make a Spotify connection code.
source/                       The widget's source files.

Paste the code into "Connection code" in the widget's iCUE settings.
The code works like a password. Do not share it or include it in screenshots.


Lyric Stage
A Spotify remote with synced lyrics for the Corsair Xeneon Edge (2560×720), built as an iCUE widget. Designed for the XL widget size on Windows.

Lyric Stage layout with placeholder content

Features

Player

Play, pause, previous, next, and skip 10 seconds back or forward
Shuffle and repeat
Volume, mute and speaker selection
Seek bar with elapsed and total time
Album art, song title and artist, with a "now playing" view
Save or remove a song from Liked Songs
Add the current song to one of your own playlists

Lyrics

Time-synced lyrics from LRCLIB, with smooth scrolling
Optional word-by-word highlighting
Timing nudge for lyrics that run early or late
Full "sing" view, or hide lyrics altogether
Adjustable size, alignment, line spacing and highlight colour

Library

Playlists in a two-column grid, with pinning
Liked songs, search, up next and recently played
Add any listed song to the queue

Dashboard

Clock and date, with 12 or 24 hour format and optional seconds
Weather with a condition symbol, in °C or °F
CPU and GPU temperature and load, RAM use, and a system temperature when a suitable sensor is available

Screen care

Idle screen with a large clock
Night dimming between hours you choose
Sleep timer that pauses playback after 15, 30 or 60 minutes
Low power mode

Customisation

Themes, accent, text and background colours, and fonts
Player on either side, adjustable width
Button size and shape, and choice of which controls show
Settings available in iCUE, with quick options on screen

Requirements

Corsair Xeneon Edge and iCUE 5.52 or later, on Windows
Spotify Premium (needed for playback control)
Your own app in the Spotify developer dashboard

Setup

In your Spotify app's settings, add the redirect URI http://127.0.0.1:8888/callback.
Install the .icuewidget file in iCUE.
Open connect.html on your PC, enter your Client ID and follow the steps.
Paste the connection code into Connection code in the widget's iCUE settings.
Optionally, enter a town for weather and choose a system temperature sensor.

If Recent reports an old connection code, run connect.html again and paste the new one.

Privacy and security
No background service or companion app
No microphone or screen capture
Network access is limited in the manifest to Spotify and its image servers, LRCLIB and Open-Meteo
LRCLIB receives song details to find lyrics, and Open-Meteo receives the town name and its coordinates
The connection code works like a password. Never commit it, share it or show it in screenshots.
Known limitations
Lyrics are not available for every song.
Sensor readings depend on what your PC reports to iCUE.
Spotify only lists the songs in your own playlists. Other playlists can still be played.
Disclaimer

This is an unofficial personal project, not affiliated with or endorsed by Spotify or Corsair. Spotify's developer rules do not allow lyric syncing or blurred album art, so check those rules before publishing or distributing it.
