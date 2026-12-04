# Deadlock Wrapped

A year-in-review page for Deadlock players, live at
[deadlockwrapped.fynnternet.com](https://deadlockwrapped.fynnternet.com). Enter a Steam name, profile
link or ID and it builds a swipeable story from public match data.

It is one static file, `index.html`, with no build step and no API key: each visitor's browser calls the
community API at [deadlock-api.com](https://deadlock-api.com) directly. A result can be linked with
`?id=<account id>&year=<year>`. Only standard 6v6 ranked and unranked matches are counted.

## Hosting

GitHub Pages serves the `main` branch. The `CNAME` file holds the address, and the domain has a `CNAME`
record for `deadlockwrapped` pointing at `itsfynn.github.io`.

## The story

1. Cover, hours played, main hero.
2. The five items the player spent the most souls on (price times purchases; an item built into a bigger
   one is counted in the bigger one).
3. Up to eight headline cards, picked for this player (see below).
4. Up to three more from the background scan.
5. The Deadlock twin.
6. Every stat, as a list.
7. A summary to save as an image or copy as text.

## Picking the headlines

Every stat goes into one catalogue (`buildCatalog`) with a score from 0 to 1 for how much of a headline
it is for this player. The highest scores get a card; everything is in the list at the end either way.
Scores come from how far the player is from normal:

- Numbers every player has (damage, last hits, accuracy, parries, crates broken and so on) are compared
  with the other eleven players of each match. A stat only makes a headline when the player out-did, or
  was out-done by, at least 85% of them. At most three of these are shown.
- Shares (souls by source, deaths on the enemy half of the map) are compared with the lobby's share.
- Counts and people (nemesis, leavers, MVPs, comebacks, streaks, rank) are scored on size, and scaled
  down when there are few matches.

The thresholds are the constants at the top of the script (`HEADLINE_SCORE`, `HEADLINE_CARDS`, ...).

## Where the numbers come from

| Stat | Source |
| --- | --- |
| Matches, hours, streaks, heroes, time of day, win rate after a loss, short and long matches | `/v1/players/{id}/match-history` |
| Items, deaths and killers, time dead, fastest death | `/v1/matches/metadata`, the player's own row |
| Lobby comparisons, souls by source, first blood, MVP, awards, soul lead, rejuvenators, leavers, nemesis | `/v1/matches/metadata`, all twelve players of each match |
| Most frequent teammate, most-met opponent | `/v1/players/{id}/mate-stats`, `/v1/players/{id}/enemy-stats` |
| Solo ults, distance, pings, pauses | Full match records, `/v1/matches/{id}/metadata` |
| Deadlock twin | Similarity search, see below |

Some definitions:

- **Leavers.** A player left if the match record has an abandon time for them. "Right after dying" means
  the abandon was recorded within 75 seconds of a death, or about five minutes after it with no death in
  between (they dropped at the death and the reconnect timer ran out). "Gone in the first minutes" means
  the abandon was recorded within the first eight minutes.
- **Comeback and throw.** The largest soul deficit of the team in a match it won, and the largest lead in
  a match it lost, read from the net worth samples before the final one.
- **Enemy side of the map.** Team 0 starts at the low end of the map's y axis, so a death on the other
  half is on the enemy side. Deaths to troopers and objectives are left out.
- **Solo ult.** An enemy's ultimate was part of the damage that killed the player, and at least 90% of
  the damage that ultimate dealt to the player's team went to the player alone. The damage log is sampled
  every 3 minutes, so "that ultimate" means its damage within the same 3-minute slice.
- **Distance.** The sum of the one-second position steps in the match record, at 0.0254 m per game unit,
  skipping jumps too fast to be travel (respawns and teleports).

## Background scan

Solo ults, distance, pings and pauses need the full record of every match (about 0.26 MB each). The scan
starts by itself when the story appears and runs while it is read; its card shows progress and is
replaced by the results. It takes a few seconds for a handful of matches and about a minute and a half
for 600. With the browser's data saver on it waits for a tap.

## Data cut-off

`DATA_UNTIL` at the top of the script is a fixed moment: only matches that started before it are counted,
so every visitor's numbers are worked out from the same set of matches. Move it forward to take in newer
matches.

## Finding a player

The search box accepts a Steam display name, a custom URL name (the part after `steamcommunity.com/id/`),
a profile link, a SteamID64 or an account ID. Display names go through `/v1/players/steam-search`.
Custom URL names are matched against stored profile URLs through `/v1/sql`, which is slow, limited to two
requests a minute per visitor and marked as deprecated by the API, so that part is best effort.

## Deadlock twin

The twin is the most similar player that can be found with a handful of requests:

1. Take the 600 players closest in number of matches on the same main hero
   (`/v1/analytics/scoreboards/players`, sorted by matches above and below the player's own count).
2. Fetch every hero they played that year (`/v1/players/hero-stats`) and score each one from 0 to 1:
   50% hero mix (the share of matches spent on the same heroes in the same proportions), 20% win rates on
   shared heroes, 15% kills, deaths and assists per match, 15% number of matches.
3. Look up country (Steam profile) and server region for the 40 best. Someone from another country, or
   another server region when a country is unknown, is preferred if they score within 5 points of the best.

It is the closest of that pool, not of every Deadlock player, and it is not guaranteed to be mutual.

Fan project, not affiliated with Valve.
