# SoulSpawners ENG

A fully localized, improved version of the SoulSpawners Minecraft plugin. Drops souls only from player mob kills, all messages in English, with `/ss chance` command and fair anti-farm logic.

## Features
- Souls drop ONLY if a player kills a living, spawnable mob (no farm abuse)
- `/ss chance` command to show true in-game drop chance
- `blacklisted-mobs` list in `config.yml` for mobs that should never drop souls
- Respects protection plugins that cancel block breaking or interaction
- Breaking an empty spawner with Silk Touch gives the spawner back
- Configurable drop rates, recipes, item
- All user-facing messages in English
- Based on the original [SoulSpawners](https://github.com/mark-sus/SoulSpawner) (MIT License) by mvk, re-localized and improved by VizionFox

## Installation
1. Put the built JAR in your server's `plugins` folder.
2. Edit `config.yml` to your liking: drop chance, item, recipe, and blacklisted mobs.
3. Restart the server.

## Blacklisting mobs
Add mob names to `config.yml`, then run `/ss reload`:

```yaml
blacklisted-mobs: ["WITHER", "WARDEN", "IRON_GOLEM"]
```

Breaking a blacklisted mob's spawner with Silk Touch destroys it without dropping a soul.

## Upgrading from 1.2 or earlier
Your existing `config.yml` keeps working. To use the blacklist, add the `blacklisted-mobs` line yourself.

## License
MIT (see LICENSE)
