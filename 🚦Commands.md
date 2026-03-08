# Available commands

## Discord

### Referee & Staff Setup
- `/linkirc [nombre] [osuId] [ircPass]`: Links a referee's osu! account and IRC password to the bot. This is required so the bot can securely send messages to Bancho on the referee's behalf.
- `/assignref [matchId] [refName]`: Assigns a specific human referee to an upcoming match or qualifier room. 
- `/startref [match-id] [referee] [match-type]`: Starts a multiplayer room along with its thread
- `/endref [match-id]`: Closes the thread for archival and the room. Saves all the live data into the database

### Scheduling & Match Creation
- `/creatematchup [matchId] [teamRed] [teamBlue] [fridayDate] [roundId]`: Creates a new Head-to-Head match. **Note:** The bot will read both players submitted schedules and generate an interactive dropdown menu in Discord. This menu highlights the exact hours where both players are available, making scheduling easier for tournament staff.
- `/reschedulematchup [matchId] [date] [hour]`: Reschedules an existing match to a new time. (Uses `DD/MM HH:mm` format).
- `/removematchup [matchId]`: Cancels and deletes a Head-to-Head match from the database.
- `/createqualifierslobby [roomId] [date] [hour] [roundId]`: Schedules a new Qualifier room.
- `/removequalifiersroom [roomId]`: Cancels and deletes a Qualifier room.
- `/generate-groups [roundId]`: Creates all 48 matches for a 8-group round robin group stage. It is hardcoded with our groups currently because of the way we formed them.
- `/generate-schedules [roundId] [fridayDate]`: Using the given availability provided by players, generates an optimal schedule for a given round. Also prints a CSV to ease editing later.
- `/import-schedules [roundId] [fridayDate] [csvAttachment]`: Imports and updates all match dates using the provided CSV file.
- `/check-availability [matchId]`: Shows the availability for each player in a match.
- `/lookup-match [matchId]`: Shows a match along with its details.
- `/match-results-embed [matchId]`: Creates an embed with the match results in order to publish it

### Scoring & Match Tracking
- `/matchups`: Displays a paginated list of all scheduled matches and their starting times.
- `/stats [roundId]`: Shows current leaderboard standings. Uses Z-Sum for the calculation, see more info [here](https://osu.ppy.sh/wiki/en/Tournaments/Common_seeding_methods). Limited to admin role
- `/importscores [osuLobbyId] [dbRoomId]`: Provide the Bancho lobby ID from the osu! website, and the bot will automatically fetch the match data via the osu! API, calculate grades, and securely save all player scores into the database. **Note:** The bot does not keep track of what lobbys have been parsed. Be careful and try to not double-parse the same room. If you do, you will have to get on Adminer to manually remove them.
- `/importscores-privaterooms [matchId] [file]`: A fallback method for private or unlisted lobbies. Allows a referee to upload a raw `.csv` file containing the match results ([check out LeoFLT's userscript for this](https://gist.github.com/LeoFLT/2a7e0c3c201a327f022aa5b61b679d3f)) to parse and save them manually.
- `/addmplinkid [matchId] [mpLinkId]`: Attaches an MP Link to a match for record-keeping. This is also a fallback in the case anything goes wrong, because currently **MP links are automatically saved once you do /endref, so there is no need to use this under normal circumstances.**
- `/preparescores [matchId]`: Makes a .csv file for compatibility with D I O's bracket.json generation tool for a given round (usually qualifiers)

## Match Manager

### Elimination Stage Manager
- `!panic`: Stops all the active timers and gets the state machine to a state where it can only be restarted with human intervention. A referee will get in touch with the players and solve anything that cause the panic to start     
- `>panic_over`: Restarts automation where it left off. Can only be triggered by a referee
- `>start [auto/assisted]`: Starts a match procedure either automatically or with active assistance
- `>stop`: Stops the match procedure
- `>firstpick [red/blue]`: Sets who will be picking first
- `>firstban [red/blue]`: Sets who will be banning first
- `>timeout [blank/red/blue]`: Triggers a timeout state that doesn't use any timeouts that the players have. A ref can use up a players timeout if they add the arguments for it
- `>setmap [slot]`: Sets a given map with their mods. Can only be used without any active procedures.
- `>maps`: Lists all available maps along picks and bans.
- `>invite`: Invites all the players to the lobby.
- `>next [slot]`: Fills out the "sheet" for the match procedure with the given slot. It is basically a macro for assisted mode
- `>win [color]`: Selects who won what map. not used in automatic mode
- `>undo`: Goes back to last recorded state in case someone messed up
- `>setscore [scoreRed] [scoreBlue]`: Take a guess

### Qualifiers Stage Manager
- `!panic`: Stops all the active timers and gets the state machine to a state where it can only be restarted with human intervention. A referee will get in touch with the players and solve anything that cause the panic to start     
- `>panic_over`: Restarts automation where it left off. Can only be triggered by a referee
- `>invite`: Iterates through the database list of players assigned to this room and sends `!mp invite #id` commands to Bancho.
- `>start`: Engages the automatic flow, loading the first map of the pool.
- `>stop`: Stops the automaton and gives back manual control to the referee
- `>setmap`: Sets a certain map from the qualifiers mappool with the proper mods for it. Can't be triggered while the automaton is active
