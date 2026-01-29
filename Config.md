# Plugin Configuration

Some miscellaneous features can be customized along with jail.

> [!NOTE]
> The "overwatch persistence across round restarts" function has been removed due to VSR concerns.

# Vanilla Permissions

Disabled by default.

Set the property to `true` to have features check for base-game permissions instead of LabAPI ones.

See also: [[permissions table | Permissions]]

# Tutorials Immune To SCP-096

Disabled by default.

Set the property to `true` to prevent tutorial roles from triggering SCP-096.

# Tutorials Immune To SCP-173

Disabled by default.

Set the property to `true` to allow SCP-173 to move while being looked at by tutorials.

# Tutorials Immune To AFK Kick

Disabled byb default.

Set the property to `true` to prevent all tutorial roles from being kicked for AFK.

# God Mode Tutorials

> [!IMPORTANT]
> This setting is overridden by [jail god mode](#god-mode)

Disabled by default.

Set the property to `true` to automatically enable god mode (invincibility) for tutorial roles.
Upon changing to a different role, god mode is reverted back to the state before becoming tutorial.

For instance if someone is made a tutorial without being in god mode, they will have god mode
while they're a tutorial, and god mode will be disabled once their role changes to something else.

# Ghost

Enabled by default.

Set the property to `false` to disable the [[ghost | Commands#ghost]] and [[targetGhost | Commands#targetGhost]] comands.

# Jail

This configuration section controls the [[jail commands and GUI | Jail]]

Set the `enabled` property to `false` to disable these features.

## Warhead Teleport

Enabled by default.

If enabled, players jailed in the facility will be teleported to the surface
when they're unjailed following the warhead detonation. 

## Decontamination Teleport

Enabled by default.

If enabled, players jailed in Light Containment Zone will be teleported to an exit
in Heavy Containment Zone when they're unjailed after decontamination.

## Pocket Fix

Enabled by default.

If enabled, players jailed in the pocket dimension will have the entry position set to the room they were captured in.
If no zone was found, a random room will be picked.

## God Mode

> [!IMPORTANT]
> This setting overrides [god mode tutorials](#god-mode-tutorials) - if jail god mode is disabled,
> jailed players will **not** have god mode regardless of the state of the god mode tutorials setting.

Disabled by default.

If enabled, jailed players will have god mode for the duration of being in jail.

## Prevent AFK Kick

Enabled by default.

If enabled, jailed players will not be AFK-kicked.

## IP Permissions

Empty by default.

Used to restrict IP viewing in the jail history GUI.
If empty, only `mt.jailData` is needed to view IPs in the GUI.
Requires [VanillaPermissions](#vanilla-permissions) to be disabled.

## Extra Positions

A list of extra towers players can be sent to.
Includes 3 towers by default.

If the tower index is not specified in the command, the default tutorial spawnpoint will be used.

# Room Teleport Offsets

Used by the `goToRoom` and `randomTeleport` commands.

Some rooms have an origin point that are inaccessible or unsafe.
These offsets make it so teleporting to such rooms won't put the player out of bounds,
nor will they die after being teleported.

RoomTypes can be viewed [here](https://github.com/Axwabo/SCPSL-Helpers/blob/labapi/Axwabo.Helpers/Config/RoomType.cs)
