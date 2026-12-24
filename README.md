<div align="center">LOST MUSIC

Discover · Listen · Lyrics · Your Library

A personal music discovery and listening experience.

Created, designed and developed by Ankit Kumar.

</div>---

About LOST MUSIC

LOST MUSIC is a web-based music player and discovery platform designed with a clean, dark interface and a modern glass-style experience.

It brings music discovery, YouTube-powered playback, synchronised lyrics, personal playlists, local audio files and listening statistics together in one place.

The project is designed primarily for mobile devices, with touch-friendly controls, animated details and a compact player that stays available while browsing different sections.

«LOST MUSIC is an independent project created by Ankit Kumar. It is not an official YouTube, YouTube Music, Instagram, LRCLIB or Audius product.»

Main Sections

Section| Description
Listen| Home screen with followed artists, recently played music, popular songs, new releases and mood-based shelves.
Discover| Search for songs and artists, use search suggestions and explore music.
Library| Access followed artists, playlists, liked songs, recent tracks and music added from your phone.
Profile| View your listening activity, favourite artists, play counts, listening time and personal statistics.

Features

1. Music Discovery

- Search for songs using YouTube's music catalogue.
- Search suggestions and recent searches.
- Browse popular music charts by supported region.
- Explore new releases and mood-based collections.
- Open artist pages and explore their available songs and playlists.
- Follow artists and revisit them later.
- Start radio-style music discovery.
- Find similar songs.

2. Music Player

- YouTube embedded music playback.
- Play and pause controls.
- Previous and next track.
- Queue and shuffle controls.
- Like songs and add them to playlists.
- Mini-player while browsing other sections.
- Song cover, artist name and playback progress.
- Open tracks in YouTube Music.
- Share song links and generated song cards.
- Volume and playback-speed controls where supported.
- Sleep timer and optional screen-awake setting.

Playback note: Music playback is provided through YouTube's own player and services. Availability, quality and playback behaviour depend on YouTube, the selected video, network conditions and device support.

3. Lyrics Experience

LOST MUSIC includes a dedicated lyrics screen with different visual styles.

Available lyric styles:

- Verse – Word-by-word lyric presentation.
- Stars – Lyrics displayed with star-based visuals.
- Line – Handwritten-style lyric presentation.
- Dots – Lyrics formed with animated dots.

Other lyrics features:

- Timed lyrics when timing information is available.
- Lyrics synchronisation with music playback.
- Adjustable lyric size.
- Devanagari-to-Latin letter display option.
- Personal ".lrc" lyric-file support.
- Controls for enabling or disabling lyric sources.

Available lyric sources in the current code:

- "LRCLIB" (https://lrclib.net/)
- "Lyrics.ovh" (https://lyrics.ovh/)
- SimpMusic lyrics service
- LyricsPlus service
- YouTube video descriptions
- User-added ".lrc" files

Lyrics availability and timing depend on the selected source. Some songs may not have lyrics or may have imperfect timing.

4. Personal Music Library

- Liked songs.
- Personal playlists.
- Followed artists.
- Recently played tracks.
- Recent searches.
- Audio files added from the phone.
- Local song renaming.
- Custom covers for local songs.
- Save a copy or remove local audio from the app.

Local audio-file records are stored using browser storage on the device. Storage limits and behaviour depend on the browser.

5. Listening Profile

Your Profile section creates a personal listening summary from activity recorded by the app.

It can include:

- Total listening time.
- Total plays.
- Number of different songs played.
- Favourite artists.
- Most-played music.
- Listening activity.
- Listening streaks.
- Shareable profile card.

These are personal in-app statistics, not official streaming-platform statistics.

6. Appearance and Personal Settings

LOST MUSIC offers several appearance and playback settings.

Appearance

- Crystal or plain style.
- Glass appearance.
- Neon-glass effects.
- Accent and glow colours.
- Background photo or black background.
- Animation and visual effects.
- Haptic feedback.
- Performance settings.

Interface

- Greeting name.
- Compact lists.
- Player cover style.
- Tab labels.
- Automatic player opening.

Music and Player

- Music chart region.
- Minimum view-count filter.
- Playback speed.
- Volume.
- Data-saver preference.
- Sleep timer.
- Keep-screen-awake option.

Lyrics

- Lyrics display style.
- Lyrics size.
- Latin-letter display.
- Timed lyrics.
- Individual lyric-source settings.

Permissions and Data

- Microphone permission.
- Notifications permission.
- Browser storage permission.
- Clear history and cache.
- Check for updates.

Some settings depend on browser and device support.

7. Optional Instagram Discovery

The source code includes an optional Instagram search connection for supported profile and hashtag information through Meta's Instagram Graph API.

This feature requires a correctly configured Meta app, account, permissions and access-token setup. It is not ready to use with placeholder credentials.

Never publish private Instagram access tokens in a public repository.

8. Installable Web App

LOST MUSIC is prepared for Progressive Web App (PWA) installation when its required manifest and icon files are available.

On supported browsers, users may be able to install it using:

- Install app
- Add to Home Screen

PWA installation requires HTTPS hosting and the correct manifest and icon files.

Installation does not mean that online music search or streaming will work offline.

---

Technology Used

The current project uses:

- HTML
- CSS
- Vanilla JavaScript
- YouTube Data API v3
- YouTube IFrame Player API
- Audius APIs
- LRCLIB and other lyrics services
- IndexedDB
- localStorage
- Media Session API
- Web Share API
- Speech Recognition API
- Notifications API
- Wake Lock API
- Browser Storage API
- Optional Firebase and social integrations

The main front-end is built without a large JavaScript framework.

Project Structure

The main project files and assets referenced by the current "index.html" include:

File| Purpose
"index.html"| Main application interface and front-end logic.
"manifest.webmanifest"| PWA installation information.
"icon-192.png"| Application and browser icon.
"icon-512.png"| Larger application icon and image fallback.
"firebase-config.js"| Optional Firebase configuration.
"social.js"| Optional social/account integration.

Keep the companion files in the correct locations. If a referenced file is missing, the feature depending on it may not work.

API Configuration

YouTube Data API

The music discovery features use YouTube Data API v3.

To configure it:

1. Open Google Cloud Console.
2. Create or select a project.
3. Enable YouTube Data API v3.
4. Create an API key.
5. Apply website/referrer restrictions and API restrictions.
6. Configure the key in the project.
7. Monitor API quota and errors.

Security: A key placed in front-end JavaScript can be seen by visitors. Restrict it to the intended website and required API. For a public production app, consider using a server-side endpoint for sensitive operations.

Instagram Configuration

Instagram integration needs valid Meta credentials, permissions and account configuration. Do not put private access tokens in public source files.

Firebase and Social Integration

The main page references "firebase-config.js" and "social.js" as separate companion files. These integrations need their own correct configuration.

Privacy and Data

The current front-end stores personal app information in browser storage, including:

- Settings and preferences.
- Liked songs.
- Playlists.
- Recent searches.
- Recently played tracks.
- Listening statistics.
- Cached results.

The app also sends requests to external services enabled in the code, which can include YouTube, lyrics providers, Audius and optional Instagram/Firebase integrations.

Local browser storage is not an encrypted cloud backup. Clearing site data or changing devices may remove locally stored information.

Current Limitations

- Music discovery depends on external APIs and their availability.
- YouTube API quota limits can affect search and charts.
- Some videos may not be available for embedded playback.
- Lyrics may be missing or incorrectly timed.
- Microphone search requires browser support and permission.
- Some device features are not supported by every browser.
- Instagram and Firebase/social features need additional configuration.
- PWA installation requires the correct assets and HTTPS hosting.
- Online search and streaming require an internet connection.

Credits and Ownership

Project Name: LOST MUSIC

Creator: Ankit Kumar

Role: Creator · Designer · Developer

LOST MUSIC is an independent project. Third-party names, services and APIs belong to their respective owners. Their mention does not imply sponsorship or endorsement.

Project Links

- GitHub Repository: https://github.com/Lostwebsite/LOST-MUSIC-IND
- YouTube Music: https://music.youtube.com/
- YouTube: https://www.youtube.com/
- LRCLIB: https://lrclib.net/
- Audius: https://audius.co/

Live Website: Add the confirmed public website URL here.

---

<div align="center">LOST MUSIC

Made with care by Ankit Kumar.

Discover your music. Make it yours.

</div>
