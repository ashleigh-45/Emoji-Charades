# Emoji Movie Challenge V3

Netlify multiplayer icebreaker for up to 25 players.

## Features
- 15 popular English/International + 15 popular Filipino movies
- synchronized host/player screen
- 15-second rounds
- 5 points per correct answer (150 maximum)
- first correct answer shown each round
- host manually reveals the answer and advances
- spacing, punctuation, capitalization, and accents ignored when checking answers
- upbeat synthesized music with mute control
- final leaderboard
- no Supabase; uses Netlify Functions + Netlify Blobs

## Deploy as a NEW repository
1. Create a new GitHub repository, e.g. `emoji-movie-challenge-v3`.
2. Upload the CONTENTS of this folder, preserving `netlify/functions/game.mjs`.
3. In Netlify choose Add new project > Import an existing project > GitHub.
4. Select the new repository.
5. Deploy. `netlify.toml` contains the publish/functions settings.
6. Open the generated `netlify.app` URL and test with one host and one player before your event.

Host chooses the room code and PIN when creating each room.
