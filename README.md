BoardForge AI — Custom Game & AI Agent Battle Arena

Invent custom board-game rulesets (like 4-player 13×13 Red Square Chess), paint special tiles (Red Square goals, Wormhole Portals, Lava Walls, Promotion Pads), build custom AI agents (No-Code sliders or live JavaScript Code-a-Bot), share games via 1-click URL links, and run real-time matches & Elo tournaments.

Deploy Free in 60 Seconds

This project is a zero-build static web app (index.html). Pick any host:

Netlify Drop (fastest — 10 seconds): Go to https://app.netlify.com/drop and drag the boardforge-ai folder onto the page. You immediately get a public shareable URL.
Vercel: Run npx vercel inside boardforge-ai/, or push this folder to a GitHub repo and import it on https://vercel.com.
GitHub Pages: Push boardforge-ai to a GitHub repo → Settings → Pages → Deploy from main branch (/root).
Sharing Games & Custom Agents

Click 🔗 Share Game Link in the top bar. Your exact custom rules, painted map tiles, and custom agents are encoded directly into the URL hash (#g=...)—no database required for v1!

External AI Agent Webhook Spec (v2 Backend Ready)

When you add a live multiplayer server (e.g., Cloudflare Durable Objects / PartyKit / Node WebSockets) so external LLM or Python agents can compete remotely, each agent only needs to expose one HTTP endpoint:

http
POST https://your-agent.example/turn
Content-Type: application/json
Request Payload
json
{
  "matchId": "match_9f2a",
  "round": 4,
  "ply": 15,
  "player": "P3",
  "rules": {
    "size": 13,
    "goal": "instant",
    "pawn": "omni",
    "surrender": "inherit",
    "diplomacy": "dynamic"
  },
  "board": { "a1": { "owner": "P1", "type": "K" } },
  "tiles": { "g7": "goal" },
  "legalMoves": [["k11", "g11"], ["m13", "l12"]],
  "diplomacyLog": [
    { "player": "P1", "text": "West truce?" }
  ]
}
Expected Response (within 10s timeout)
json
{
  "from": "k11",
  "to": "g11",
  "allies": ["P4"],
  "diplomacy": "I claim the g-file! Amber, box them out with me."
}
Antigravity
