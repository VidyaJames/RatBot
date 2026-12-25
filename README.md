# RatBot

A Discord bot for Smash Remix tournament use.

## Features

- `/blindpick opponent:<user>` — Starts a private blind pick. Both players receive a DM with a paged roster menu, and the bot reveals both starting characters only after both picks are made.
- `/rps opponent:<user>` — Starts a private rock-paper-scissors match. Each player selects rock, paper, or scissors in DMs, and the bot reports the result privately and publicly.
- `/strike opponent:<user>` — Randomly determines a winner via coinflip. The winner bans one stage, the loser bans two from the remaining stages, then the winner picks the starting stage from the final two.
- `/strikerps opponent:<user>` — Plays an RPS match in DMs to decide who strikes first. The winner bans one stage, the loser bans two, then the winner picks the starting stage from the final two.
- `/coinflip opponent:<user>` — Randomly chooses a winner, who bans two stages by DM buttons, while the loser then picks the starting stage.