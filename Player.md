*work in progress
# Player

## Components
### Character Controller Component
The Character Controller is a Unity component that is used in 1st or 3rd person player controls that do not use rigidbody physics. Instead of Rigidbody, it does not have gravity and friction, but it can handle slopes and steps. This allows us to write our own physics properties that are similar to Smash.

### Character ID
The Character ID is a scriptable object that defines everything that makes up a character. Each character will have their own Player ID with different parameters. When a game starts, the player will read the Character ID that it is assigned to and updates the Player and Attack controllers with the necessary properties in order to behave as the character selected.

### Player Controller
The player controller defines the player physics and controls.

### Attack Controller
The attack controller is separated away from the player controller to handle complex combos and a variety of smash attacks unique to each player.

The moveset for each player is built on a bare-bones framework that defines each attack on every angle, when grounded or in air. An attack can be a regular melee, a projectile or others depending on the needs. The attack controller will interface with the moveset framework of a particular character in order perform the appropriate attacks. 