# Jail

Jail lets moderators bring rule-breakers into the towers on Surface, saving their gameplay state.

This feature can be disabled in the [[config | Config#jail]]

When jailing a player, their gameplay information (role, items, effects) will be saved.
Upon unjailing, this state will be restored, allowing them to continue playing.

Two commands exist to jail/unjail people:

## `jail`

The simple `jail` command toggles the jailed state of each target.
Players not in jail will be jailed, and players who were in jail will be unjailed.

Usage: `jail <players> [towerIndex]`

Examples:

- `jail 2.3 1` - sends players 2 and 3 into the second jail tower
- `jail 3` - if player 3 is jailed, they will be unjailed, and vice versa

## `jailWithMe`

This commands works based on the sender's state.

If the sender is not jailed, they and the targets will be jailed.
If the sender is in jail, they and the targets will be unjailed.

Usage: `jwm <players> [towerIndex]`

Examples:

- `jwm RuleBreaker`
    - If the sender is not jailed:
        - Jails the sender
        - Jails player `RuleBreaker` if they aren't already jailed
    - If the sender is in jail:
        - Unjails the sender
        - Unjails player `RuleBreaker` if they're currently in jail
- `jwm 2.3.4`

# Remote Admin GUI

A Remote Admin Option has been added to track previously jailed players,
in case the jailed player leaves and the staff forgets who they were.

If you wish to hide this option in your RA, type `raOpt hide $jailed` in the Text-Based Remote Admin.

> [!NOTE]
> Remote Admin Options are not currently compatible with [CedMod](https://github.com/CedModV2/CedMod)

Click the `REQUEST` button to view the previous player.

Click the `REQUEST IP` button to view the next player.

Click the `REQUEST AUTH` button to reveal the current entry's Steam ID and IP.
IP access may be further configured in the [[config | Config#jail-history-ips]]

Click the `EXTERNAL LOOKUP` button to clear the list.
If the button is disabled, configure the server as shown [here](https://github.com/Axwabo/CommandSystem/wiki/Options)

The green double-page icon can be clicked to copy the player's nickname, Steam ID or IP.

![Previously Jailed GUI in the Remote Admin](jail.png)
