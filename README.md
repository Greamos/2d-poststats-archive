# 2d-poststats-archive

Parsed Deadlock post-game artifacts, mirrored from the `2d-poststats` helper. One folder per match, about 2 MB each:
`matches/<id>/demo.json` plus thirteen Parquet files under `matches/<id>/demo/`.

It exists so the map in [Greamos/deadlock-postgame-map](https://github.com/Greamos/deadlock-postgame-map) can draw a
match's full layers — troopers, fog, ziplines, deaths, hero damage, names — without a server and without any quota
being spent. The page reads, in order: its own local cache, the companion on the player's machine, the helper box, and
then this store.

## Shape

```
index.json                       every match here, with its size and family count
matches/<id>/demo.json           the index for one match: families, columns, the extent the map draws
matches/<id>/demo/N.parquet      the artifacts, thirteen of them
```

`artifact` paths inside a match's `demo.json` are **relative to that match's folder** (`demo/0.parquet`), so the same
document works whether it is read from a folder on disk, from the helper, or from this repository.

## What is in a match

| family | what it draws |
|---|---|
| `minions`, `creeps`, `creepsBoss`, `neutrals`, `creepCells` | troopers and camps, per body per second |
| `objectives` | guardians, walkers, shrines and their state changes |
| `kills`, `deaths` | the kill feed and where each one happened |
| `players` | the scoreboard series: souls, K/D/A, damage |
| `items` | purchases and sales, the build over time |
| `fow`, `ziplines`, `board`, `result` | fog samples, zipline lanes, the board, the winner |

The numbers are the game's own, read out of its replay by `localdemo`; nothing here is inferred by a language model.

## Data that belongs to other people

A match names the twelve players in it, exactly as the post-game screen does. If you are one of them and you want your
name out of this archive, open an issue with the match id and it will be removed — the same policy the helper applies,
and the reason every folder is plain files and one commit.

Valve deletes replays after roughly thirty days; these parse files are the only durable copy of a match once that
window closes.

## Regenerating

`tools/publish_match.sh` in the mod repository, or the helper's own publisher, which runs after every successful parse.
