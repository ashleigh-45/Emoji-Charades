NETLIFY-ONLY MULTIPLAYER SETUP

This version does not use Supabase. It uses:
- Netlify Functions for the shared API
- Netlify Blobs for rooms, players, and scores
- Browser polling for synchronized start and timing

DEPLOYMENT
1. Unzip this package.
2. Put the entire extracted folder in a Git repository, because Netlify needs a build step to install @netlify/blobs and deploy the Function.
3. In Netlify, choose Add new project > Import an existing project.
4. Connect the repository.
5. Keep build command blank; publish directory is set by netlify.toml.
6. Deploy.

GAME FLOW
1. Host selects I'M THE HOST, creates a room and private PIN.
2. Host shares the Netlify site link and room code.
3. Up to 25 players join with unique nicknames.
4. Host clicks START FOR EVERYONE.
5. All players share the same server timestamp, 15-second question, 3-second reveal, and automatic progression.
6. After 30 questions, each player sees the final leaderboard.

LIMITATION
Netlify Blobs is designed for key/value storage, not relational or highly transactional workloads. This game avoids one shared counter: each player has a separate blob, which reduces write collisions. It is suitable for a friendly icebreaker, not a high-stakes or prize-bearing competition.
