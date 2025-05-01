# 🛏️ Personalized Spawn Management
Give your players full control over their journey! With TeleportWay, players can effortlessly set their personal spawn point anywhere in the world — be it a cozy cabin, a fortified base, or a secret mountain hideaway.

- Instantly teleport back to your custom spawn with a simple command.

- Changed your mind? Players can easily delete or update their spawn location at any time.

## Commands

Arguments: **<>** required, **[]** optional

- **/setspawn**: Creates a new spawn for the player running the command. **Requires: teleportway.command.setspawn**

> Can be in multiple ways:
>
> > /setspawn [target player] : This will set the target player spawn to your own position. **Requires: teleportway.command.setspawn.others**
> >
> > /setspawn [x] <y> <z> : This will set your spawn to x, y, z position. **Requires: teleportway.command.setspawn.pos**
> >
> > /setspawn [target player] [x] <y> <z> : This will set the target player spawn to x, y, z position. **Requires: teleportway.command.setspawn.others.pos**

- **/spawn**: Teleports the players to its spawn. If not found, it will teleport to default one. **Requires: teleportway.command.spawn**

> Can be in multiple ways:
>
> > /spawn [target player] : This will teleport you to target player's spawn. **Requires: teleportway.command.spawn.others**

- **/delspawn**: Deletes player's spawn. **Requires: teleportway.command.delspawn**

> Can be in multiple ways:
>
> > /delspawn [target player] : This will delete the target player spawn. **Requires: teleportway.command.delspawn.others**

## Messages
These are found inside messages.yml:

- **no-spawn**: When you don't have any spawn.
- **no-spawn-others**: When no spawn is found for target player.
- **setspawn-success**: Using command /setspawn is successful.
- **setspawn-fail**: Using command /setspawn failed, check console maybe.
- **delspawn-success**: Using command /delspawn is successful.
- **delspawn-fail**: Using command /delspawn failed, check console maybe.