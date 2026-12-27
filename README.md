# Mocap Plus - Iron's Spells

Records spells of [Iron's Spells 'n Spellbooks](https://modrinth.com/mod/irons-spells-n-spellbooks). Actors cast them like the recorded player.

`/mocap settings addons irons_spells spells_hurt false` turns off their damage.

Needs [Mocap Plus](https://modrinth.com/mod/mocap-plus) 1.5.4 or newer. Only needed on the server.

## Building

Put the jars of Mocap Plus, Iron's Spells and the mods it needs in `libs/neoforge` (with `-local` at the end of the name) and run `gradlew build`. `gradlew runClient -PclientTest -Pforge` tests it in the game. Each Minecraft version is on its own branch.
