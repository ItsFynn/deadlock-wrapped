# Deadlock Wrapped

A year-in-review page for Deadlock players, live at
[deadlockwrapped.fynnternet.com](https://deadlockwrapped.fynnternet.com). Enter a Steam name, profile
link or ID and it builds a swipeable story from public match data.

It is one static file, `index.html`, with no build step and no API key: each visitor's browser calls the
community API at [deadlock-api.com](https://deadlock-api.com) directly. A result can be linked with
`?id=<account id>`. It covers 2026 (`YEAR` in the script); only standard 6v6 ranked and unranked matches
are counted.

## Hosting

GitHub Pages serves the `main` branch. The `CNAME` file holds the address, and the domain has a `CNAME`
record for `deadlockwrapped` pointing at `itsfynn.github.io`.

## The story

1. Cover, hours played, main hero (with a pie of the year's matches by hero: the top three, each in
   that hero's colour from the game, and the rest).
2. The five items the player spent the most souls on (price times purchases; an item built into a bigger
   one is counted in the bigger one).
3. Up to eight headline cards, picked for this player (see below).
4. Up to three more from the background scan.
5. The Deadlock twin.
6. A summary (the top item, up to seven of the headlines shown, and the twin) with the share buttons.
7. A last page with a menu of every stat, to look any one of them up.

The last page also shows the version (`BUILD` in the script), to tell which build is live.

## Sharing

Every page has a **Share** button in its corner that shares that page alone, as a 1080 x 1350 picture.
**Share all** on the summary does the same for every card (the summary first, then the story in order).
The pictures go, with a line of text and the site's address, to the device's share sheet, where X,
Instagram and the rest take over. A web page cannot post into those apps itself. Where the browser cannot
share files, the picture is saved instead (a ZIP for the whole set) and a "Post on X" link opens a post
with the text and address filled in. **Save images** always saves the ZIP. Each picture carries the
site's address.

The pictures are drawn by the page itself (`paintCard`): it reads where the browser put every word,
image and line of a card and repeats that on a canvas, so there is no screenshot library. `SITE_URL` at
the top of the script is the address printed on them.

## Picking the headlines

Every stat goes into one catalogue (`buildCatalog`) with a score from 0 to 1 for how much of a headline
it is for this player. The highest scores get a card; the rest can be opened from the menu on the last page.
Scores come from how far the player is from normal:

- Numbers every player has (damage, last hits, accuracy, parries, crates broken and so on) are compared
  with the other eleven players of each match. A stat only makes a headline when the player out-did, or
  was out-done by, at least 85% of them. At most three of these are shown.
- Shares (souls by source, deaths on the enemy half of the map) are compared with the lobby's share.
- Counts and people (nemesis, leavers, MVPs, comebacks, streaks, rank) are scored on size, and scaled
  down when there are few matches. A nemesis needs at least six kills on the player, across more than one match
  or ten or more in total.

The thresholds are the constants at the top of the script (`HEADLINE_SCORE`, `HEADLINE_CARDS`, ...).

## Where the numbers come from

| Stat | Source |
| --- | --- |
| Matches, hours, streaks, heroes, time of day, win rate after a loss, short and long matches | `/v1/players/{id}/match-history` |
| Items, deaths and killers, time dead, fastest death | `/v1/matches/metadata`, the player's own row |
| Lobby comparisons, souls by source, first blood, MVP, awards, soul lead, rejuvenators, leavers, nemesis | `/v1/matches/metadata`, all twelve players of each match |
| Most frequent teammate, most-met opponent | `/v1/players/{id}/mate-stats`, `/v1/players/{id}/enemy-stats` |
| Solo ults (on the player and by the player), ult that killed you most, distance, pings, pauses | Full match records, `/v1/matches/{id}/metadata` |
| Lobby regular | Hero line-ups of every match, against `/v1/analytics/hero-stats` for all players |
| Deadlock twin | Bracket pairing, see below |

Some definitions:

- **Leavers.** A player left if the match record has an abandon time for them. "Right after dying" means
  the abandon was recorded within 75 seconds of a death, or about five minutes after it with no death in
  between (they dropped at the death and the reconnect timer ran out). "Gone in the first minutes" means
  the abandon was recorded within the first eight minutes. Other players leaving is only counted in
  matches the player did not quit themselves, and the leavers card is not shown next to a rage quitter
  or rage baited card.
- **Comeback and throw.** The largest soul deficit of the team in a match it won, and the largest lead in
  a match it lost, read from the net worth samples before the final one.
- **Enemy side of the map.** Team 0 starts at the low end of the map's y axis, so a death on the other
  half is on the enemy side. Deaths to troopers and objectives are left out.
- **Solo ult.** An enemy's ultimate was part of the damage that killed the player, and at least 90% of
  the damage that ultimate dealt to the player's team went to the player alone. The damage log is sampled
  every 3 minutes, so "that ultimate" means its damage within the same 3-minute slice.
  The same test the other way round gives the hero the player solo-ulted most.
- **Lobby regular.** The hero that was in the player's matches most often compared with how often it is
  in anyone's: its share of the matches the player spent on another hero, against its share of all
  matches in the same period for a player on another hero.
- **Your build.** The item the player spent the most souls on while on their main hero, followed by the
  hero's name.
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

Twins are mutual: if B is A's twin, A is B's twin. That holds because players are paired inside a
bracket that every member works out identically, rather than each player searching around themselves:

1. Main hero: the hero with the most matches that year (then most wins, then lowest hero id).
2. Band: a fixed range of match counts on that hero (`twinBand`: single counts at the low end, about 10%
   wide further up).
3. Block: the players of that hero and band, ordered by average net worth per match
   (`/v1/analytics/scoreboards/players`), are cut into blocks of 800. Players with exactly the same value
   stay in the block where their run of equal values starts.
4. Of the block, only players whose own main hero is this hero are kept. That is the bracket.
5. Every pair in the bracket is scored from 0 to 1: 50% hero mix (the share of matches spent on the same
   heroes in the same proportions), 20% win rates on shared heroes, 15% kills, deaths and assists per
   match, 15% number of matches. A pair from two different known countries gets 0.05 on top.
6. Pairs are taken from the most similar down, skipping any pair with a player who is already paired.
   The pair containing the viewer is their twin.

A bracket with an odd number of players leaves one without a twin, and a player alone in a bracket has
none; the twin card is then left out. Mutuality relies on every visitor getting the same data, which is
what `DATA_UNTIL` is for: moving it forward can change the pairs.

Fan project, not affiliated with Valve.
