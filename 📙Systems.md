# Overview
Since I'm a mechanical engineering student, the two main match management systems are based in a model known as Discrete Event System. All the possible states (+ some other auxiliary ones) found in a match for a given tournament ruleset are in each match manager. The DES model allows for two different refereeing paradigms; manual (or assisted) and automatic, so the referee has complete control over matches. It doesn't really matter what happens to the automaton, while it maintains the ability to send messages across discord and bancho, everything will be fine

# Qualifiers Stage Match Manager

This automaton is specifically designed to handle **Qualifier Lobbies** where players play through a fixed map pool sequentially.

### Workflow & State Machine

The core logic relies on this state machine to ensure the match progresses linearly and safely 

![image](https://ssconexion.github.io/ss-integrated-management-server/dot_inline_dotgraph_2_org.svg)

|**State**|**Description**|
|---|---|
|`Idle`|System is waiting for internal processing or initialization.|
|`WaitingForStart`|Map is selected, settings are applied, and the system is waiting for players to ready up or the timer to finish.|
|`Playing`|The map is currently being played. The system monitors for the "Match Finished" bancho message.|
|`MatchFinished`|The entire pool has been played.|
|`MatchOnHold`|**Panic Mode**. The system pauses all automation and awaits human intervention.|

### Core Mechanics

- The referee will engage the auto mode once everyone is in the room and ready to go

- The automaton will iterate over all the maps in the mappool and finish up once it has gone over all of them.

### Safety & Manual Overrides (Panic System)

To comply with tournament regulations regarding automation safety, the system includes a **Panic Protocol** that can be triggered by the referee or authorized staff via IRC or Discord commands. All IRC chat and gameplay logs are actively mirrored and retained in the match's Discord thread. This ensures that when a human referee takes over, they can instantly read the match history and context with minimal interference. **Whenever a match starts, the bot outputs an IRC join command in Discord that can be used by the referee to manually join the lobby if the integrated server experiences connection issues.**

- **`!panic`**: Stops everything and pings all referees. The automaton will only leave this state if a referee allows it with the `>panic_over` directive.
        
- **`>panic_over`**: Restarts automation where it left off. Can only be triggered by a referee

### Commands & Misc

Check the commands page in the wiki for a complete list of available commands.

# Elimination Stage Match Manager

It handles **Head-to-Head (1v1 or Team vs Team)** matches. Unlike the linear flow of qualifiers, this module manages a dynamic, turn-based environment involving banning phases, picking phases, score validation, and win condition checks (Best Of X).

### Workflow & State Machine

The match logic is governed by a complex state machine that dictates whose turn it is and what actions are valid.

![image](https://ssconexion.github.io/ss-integrated-management-server/dot_inline_dotgraph_1_org.svg)

|**State Category**|**States**|**Description**|
|---|---|---|
|**Initialization**|`Idle`|System is waiting for referee input or configuration|
|**Banning Phase**|`BanPhaseStart`, `WaitingForBanRed`, `WaitingForBanBlue`|The system enforces map bans based on the configured order.|
|**Picking Phase**|`PickPhaseStart`, `WaitingForPickRed`, `WaitingForPickBlue`|The system waits for the active team to select a map from the pool.|
|**Gameplay**|`WaitingForStart`, `Playing`|A map is loaded, timer is running, or players are currently playing.|
|**Resolution**|`MatchFinished`|One team has reached the win condition.|
|**Interrupts**|`OnTimeout`, `MatchOnHold`|A timeout is active or the match is paused via Panic Mode.|

### Core Mechanics

- For each map that players pick, it will be validated in order to ensure it is a valid map (cant pick what is already picked/banned or TB)

- Tiebreaker is automatically picked if the conditions for it are met.

- Scores are processed with the following regex: `^(.*) finished playing \(Score: (\d+),`. This helps determine who wins the point and show it to the players afterwards

- If the pick stage timer runs out and the player hasnt picked a map yet, the opponent will get to pick for them instead without altering the picking order
    
- If the round configuration specifies `BanRounds == 2` and `BanMode == SpanishShowdown`, the system interrupts the picking phase after 4 maps have been played to allow a second set of bans. This can be modified to your liking in order to have the ban rounds however you see fit.

### Safety & Manual Overrides (Panic System)

To comply with tournament regulations regarding automation safety, this system also includes a **Panic Protocol** that can be triggered by the referee or authorized staff via IRC or Discord commands. All IRC chat and gameplay logs are actively mirrored and retained in the match's Discord thread. This ensures that when a human referee takes over, they can instantly read the match history and context with minimal interference. **Whenever a match starts, the bot outputs an IRC join command in Discord that can be used by the referee to manually join the lobby if the integrated server experiences connection issues.**

- **`!panic`**: Stops all the active timers and gets the state machine to a state where it can only be restarted with human intervention. A referee will get in touch with the players and solve anything that cause the panic to start
        
- **`>panic_over`**: Restarts automation where it left off. Can only be triggered by a referee

### Commands & Misc

Check the commands page in the wiki for a complete list of available commands.

# Other systems
There is a lot of convoluted stuff that is done outside of the Match Handlers, so I'd like to keep all of those behaviours here

## Scheduling algorithm
(todo)