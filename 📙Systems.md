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
Our format for storing player avaiability is as follows:
`000000000000000000000000|000000000000000000000000|000000000000000000000000|000000000000000000000000`
Where the first 24 bits represent friday, with the MSB being 23utc-1 and the LSB being 0utc-1. This pattern is repeated for saturday, sunday and monday. Whis this in mind, we can get all the "good" slots for each matches by performing an AND operation on each 24 bit string for each player. Then, the algorithm proceeds likes this:

- Generates slots across **2 weeks × 4 days × 8 hours** (16:00–23:00), giving 64 real slots
- Days map as: 0=Friday, 1=Saturday, 2=Sunday, 3=Monday
- Penalties are applied to discourage undesirable slots:
  - Friday (`day=0`) → penalty **3** (slightly undesirable)
  - Monday (`day=3`) → penalty **50** (heavily discouraged)
- A special **"Limbo" slot** (id=999) with penalty **10,000** is added as a last resort for incompatible players

After the setup is done, the constraint problem solver (`Google-OR-Tools`) will try to get all the schedules following these criteria:

- Every match gets **exactly one** slot assigned
- If either player is unavailable at a slot, that slot is **forbidden** for their match
- No player can play **more than one match in the same slot**
- No player can play **more than 2 matches per week**
- Avoids penalized slots (Fridays, Mondays, Limbo)
- Spreads matches across slots by **penalizing slot concentration** (using count² × 20), so matches don't all pile up at the same time

The solver will then run for as long as needed, with an upper limit at 30 seconds, and after it is done it will do the following:

- Converts slot indices back to real dates using `baseDate + (week-1)*7 + dayIndex` days, with a **UTC+1 → UTC adjustment** (`-1 hour`)
> This should not be done like this, for it gets the job done. You will need to adjust this as the timezone changes if you country does it.
- Saves `StartTime` to the DB for each match
- Posts a **CSV file** to Discord with the schedule, plus an embed showing the solver's objective cost and a warning if any matches ended up in the Limbo slot


## Internal Bracket Management
This repository's original intent was to be able to 100% be able to manage a tournament on its own without going to external services, so this was an natural evolution of all the systems up to this point. Using a double elimination bracket that starts from round of 32 from Challonge as a base, matches will be created for each round as they are required. At each given point, you will have at least matches for the round being played and the next round created in order for them to be assigned correctly.

### Bracket generation

- `/generate-bracket-round [stage] [roundId]:` This is a command that **seeds the database with empty match rooms** for a given tournament stage. It's essentially the setup step because it doesn't assign players, it just creates the match skeletons with their routing (where winners and losers go next). At the end it saves everything to the DB. Each stage is handled independently, so you call this once per stage as the tournament progresses. 

This was done like this mainly because we cannot guarantee that rounds will be created ahead of time. As I'm writing this, we are working on getting this on a better state, so this is a really heavy WIP (It can still be used, but lots of manual intervention will be needed)

### Player routing

After a match ends, **each player will be routed to their next matches** in the bracket, based on them winning or losing the match. It will do the following at the end of a match:

- Looks up the current match's `WinnerToMatchId` and `LoserToMatchId`
- For each, it will figure out whether the player should be **Red or Blue team** in the next match
  - This is a very intricate part of the code, and will be expanded upon below
- Writes the player's ID into `TeamRedId` or `TeamBlueId` of the target match room
- Saves to DB

### Determining the team color for the next match

There is a very lengthy part of the code just for doing this on the fly without querying the database, as we already know how the bracket will look. We can take advantage of that and write a set of rules that will inequivocably determine the team color as challonge would do:

- Losers bracket arrivals (after RO32, rooms 17–24)
  - Odd source → Red, Even source → Blue
  - This ensures the two players entering each losers room don't collide on the same side

- All other players falling to losers from winners after RO32
  - Always assigned Red, since the other slot (Blue) will be filled by whoever is already surviving in the losers bracket

- Grand Finals (room 62)
  - The winner of Winners Finals (room 60) → Red
  - The winner of Losers GF (room 61) → Blue

- Winners bracket matches (25–32, 45–48, 55–56, 60)
  - Odd source → Red, Even source → Blue

- Losers bracket matches (everything else)
  - Even source → Red (flipped compared to winners)