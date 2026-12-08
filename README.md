# Sablemetrics database

The shared database behind the Sablemetrics apps: Pokémon Champions game data and tournament results, as plain CSV
files (names instead of ids, so they open in any spreadsheet). The apps read it so you don't have to collect it yourself.

Last updated: 2026-12-08

## Using it

Sablemetrics reads this repository on its own: it downloads it when it has no database yet, and tells you when a newer
version is here (**Update now**, also in **Settings › Database**). Without internet on that computer, download this
repository elsewhere (**Code › Download ZIP**), unzip it, and use **Import a downloaded copy** in Settings › Database.
Its data then matches this repository exactly (your own teams, settings and logs are never touched).

## Files

| File | Rows | What it holds |
| --- | ---: | --- |
| [natures.csv](data/natures.csv) | 25 | Natures and the stats they raise and lower |
| [abilities.csv](data/abilities.csv) | 228 | Abilities and what they do |
| [items.csv](data/items.csv) | 178 | Held items and what they do |
| [moves.csv](data/moves.csv) | 520 | Moves: type, category, power, accuracy, PP, priority, target, effects |
| [pokemon.csv](data/pokemon.csv) | 374 | Pokémon and Megas: types, base stats, Mega stones |
| [pokemon_abilities.csv](data/pokemon_abilities.csv) | 768 | Which abilities each Pokémon can have |
| [learnsets.csv](data/learnsets.csv) | 23,211 | Which moves each Pokémon can learn |
| [formats.csv](data/formats.csv) | 5 | Formats and regulations, with their official dates |
| [format_pokemon.csv](data/format_pokemon.csv) | 1,313 | The Pokémon legal in each regulation |
| [format_items.csv](data/format_items.csv) | 609 | The items legal in each regulation |
| [tournaments.csv](data/tournaments.csv) | 1,519 | Tournaments: date, region, size, top cut |
| [teams.csv](data/teams.csv) | 54,297 | Each player's result at a tournament: placement, record, opponents' win rates |
| [team_members/](team_members/) (2 parts) | 320,196 | The six Pokémon of each team with item, ability, nature, moves and stat points where known |
| [matches.csv](data/matches.csv) | 119,170 | Round-by-round results: who played whom and who won |
| [mechanics_changes.csv](data/mechanics_changes.csv) | 6 | Balance changes per regulation (a move's accuracy, power or effect chance changing) |
| [source_usage.csv](data/source_usage.csv) | 33,466 | Each format as Pokémon Showdown sees it: usage from its replays and Smogon's monthly ladder statistics, and Smogon's sample sets |
| [source_meta.csv](data/source_meta.csv) | 7 | What source_usage.csv stands on per format: games or battles counted, and when |
| [game_changes.csv](data/game_changes.csv) | 51 | Other changes per regulation: moves Pokémon can newly learn, ability texts, Pokémon stats, types or abilities |
| [legacy_dex.csv](data/legacy_dex.csv) | 1,735 | Pokémon, moves, abilities and items from other games, not available yet (reference only) |
| [legacy_events.csv](data/legacy_events.csv) | 137 | Official events from earlier games (training data for the mechanics models) |
| [legacy_teams/](legacy_teams/) (3 parts) | 59,193 | Team sheets from those events (no player names) |
| [legacy_matches.csv](data/legacy_matches.csv) | 240,109 | Round-by-round results from those events |
| [ranked_snapshots.csv](data/ranked_snapshots.csv) | 7 | In-game ranked ladder snapshots: format, season, date |
| [ranked_pokemon.csv](data/ranked_pokemon.csv) | 1,809 | Each snapshot's Pokémon ranking |
| [ranked_detail.csv](data/ranked_detail.csv) | 72,047 | Each ranked Pokémon's most used moves, items, abilities, natures (with shares) and teammates |
| [ranked_spreads.csv](data/ranked_spreads.csv) | 48,771 | Each ranked Pokémon's most used stat point spreads, with shares |
| [upcoming_events.csv](data/upcoming_events.csv) | 66 | Upcoming official events: name, dates, place |
| [localized_names.csv](data/localized_names.csv) | 10,717 | Pokémon, moves, abilities, items, natures and types in Spanish, French, German, Italian, Japanese, Korean and Chinese (official names, with the game's short text where there is one) |

Every file is UTF-8 CSV with a header row and LF line endings. A large table is split into parts of at most 20 MB
(each with the header row), well under GitHub's limits; `manifest.json` lists every file with its row count, so an app
reads exactly what was published and can tell an incomplete download. Tournaments, teams and events are linked by keys made
from their content (a tournament's format, name and date), so they stay the same from one update to the next.

## Notes

- Tournament results are the players' public results; legacy team sheets carry no player names.
- Images are not included (the apps fetch their own).
- See [THIRD_PARTY_NOTICES.md](data/THIRD_PARTY_NOTICES.md) for the licences of the open-source parts.

## Licence

Free to use, copy, change and share, for anything, under the [MIT License with attribution](LICENSE): if you use
this data publicly (a website, app, article, video or dataset), credit **Sablemetrics** and link to
https://github.com/sablemetrics/database. For example: *Data: [Sablemetrics](https://github.com/sablemetrics/database)*.
Parts from open-source projects keep their own licences ([THIRD_PARTY_NOTICES.md](data/THIRD_PARTY_NOTICES.md)).
Pokémon and all respective names are trademarks of Nintendo, Creatures Inc. and GAME FREAK inc.; Sablemetrics is an
unofficial fan project, not affiliated with or endorsed by them.
