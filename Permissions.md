# Permissions Table

The following table includes the LabAPI and base-game permissions required for each feature.

If no LabAPI permission is specified (`-`), the command only checks base-game permissions.

| Feature               | LabAPI            | Base-Game                     |
|-----------------------|-------------------|-------------------------------|
| `ahp`                 | mt.ahp            | PlayersManagement             |
| `ball`                | mt.ball           | GivingItems                   |
| `breakDoors`          | mt.breakDoors     | FacilityManagement            |
| `dropInventory`       | mt.dropInventory  | PlayersManagement             |
| `dropItem`            | mt.dropItem       | GivingItems                   |
| `dropSize`            | mt.dropSize       | GivingItems                   |
| `enums`               | -                 | -                             |
| `explode`             | mt.explode        | ForceclassToSpectator         |
| `ghost`               | mt.ghost          | Effects                       |
| `goToRoom`            | -                 | PlayersManagement             |
| `grenade`             | mt.grenade        | GivingItems                   |
| `instaKill`           | mt.instaKill      | ForceclassWithoutRestrictions |
| `jail` `jailWithMe`   | mt.jail           | PlayersManagement             |
| Jail History          | mt.jailHistory    | PlayersManagement             |
| Jail Sensitive Data   | mt.jailData       | PlayerSensitiveDataAccess     |
| `pMute` `pUnmute`     | mt.mute           | PlayersManagement             |
| `position add`        | mt.setPosition    | PlayersManagement             |
| `position get`        | mt.getPosition    | GameplayData                  |
| `position set`        | mt.setPosition    | PlayersManagement             |
| `pryGates`            | mt.pryGates       | FacilityManagement            |
| `ragdoll`             | mt.ragdoll        | ForceclassWithoutRestrictions |
| `randomTeleport`      | mt.randomTeleport | PlayersManagemnt              |
| `regeneration`        | mt.regeneration   | Effects                       |
| `rocket`              | mt.rocket         | ForceclassWithoutRestrictions |
| `roundLockForceStart` | -                 | RoundEvents                   |
| `scale`               | mt.scale          | PlayersManagement             |
| `scp096Immunity`      | mt.scp096Immunity | PlayersManagement             |
| `scp173Immunity`      | mt.scp173Immunity | PlayersManagement             |
| `targetGhost`         | mt.targetGhost    | Effects                       |
| `teleportX`           | mt.teleportX      | PlayersManagement             |
