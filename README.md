# Mujicc Buoott

Mujicc Buoott is a prefix-based Discord music bot built with Node.js, Discord.js 14 and Discord Player v7.

## Features

- `-p song name` — searches SoundCloud and queues a result.
- `-p <Spotify track URL>` — resolves Spotify metadata and attempts supported-source bridging.
- `-plplay <Spotify playlist URL>` — resolves playlist metadata and attempts to queue playable matches.
- `-p <SoundCloud URL>` — plays supported SoundCloud content.
- `-pause`, `-resume`, `-skip`, `-stop`, `-leave`
- `-queue`, `-np`, `-volume 50`, `-remove 2`, `-help`

## Important source limitations

- The official Discord Player v7 extractor bundle supports SoundCloud streaming and Spotify search/metadata. Spotify itself does **not** provide a playable audio stream through this extractor. Bridging attempts to find a playable equivalent on a supported source; a match is not guaranteed.
- YouTube playback is not supported by the official Discord Player v7 extractors. The bot explicitly rejects YouTube URLs rather than attempting unofficial extraction.
- Only play audio you have permission to use, and follow the relevant platform terms.

## Requirements

- Node.js 22.12 or newer (use a current supported LTS release)
- FFmpeg installed and available in your system PATH
- A Discord application/bot created in the Discord Developer Portal

## Setup

1. Download/clone this repository.
2. Open a terminal in the project folder.
3. Install packages:

   ```bash
   npm install
   ```

4. Copy `.env.example` to `.env`.
5. Open `.env` and add your Discord bot token:

   ```env
   DISCORD_TOKEN=your_bot_token_here
   PREFIX=-
   ```

6. In Discord Developer Portal → Bot, enable **Message Content Intent**.
7. Invite the bot using OAuth2 URL Generator with the `bot` scope and these permissions:
   - View Channels
   - Send Messages
   - Read Message History
   - Connect
   - Speak
8. Start the bot:

   ```bash
   npm start
   ```

## Commands

| Command | Description |
|---|---|
| `-p Believer` | Search and play |
| `-p https://soundcloud.com/...` | Play supported SoundCloud URL |
| `-p https://open.spotify.com/track/...` | Resolve Spotify track and attempt matching |
| `-plplay https://open.spotify.com/playlist/...` | Resolve Spotify playlist and attempt matching |
| `-pause` | Pause |
| `-resume` | Resume |
| `-skip` | Skip |
| `-stop` | Stop and clear queue |
| `-leave` | Stop and leave |
| `-queue` | Show queue |
| `-np` | Current track |
| `-volume 50` | Set volume |
| `-remove 2` | Remove upcoming track number 2 |
| `-help` | Help |

## GitHub safety

- Never commit `.env`.
- Never paste your bot token into public code, screenshots, issues or chat.
- If a token is exposed, reset it in the Discord Developer Portal immediately.
