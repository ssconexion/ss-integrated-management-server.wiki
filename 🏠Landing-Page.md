![image](https://methalox.s-ul.eu/07ft7yYW)
> ⚠️ This wiki is still WIP
# Welcome to the wiki
We will try to keep this up to date

# Key Features

- **Testing Suite:** Lots of tests included to verify all the tournament matches flow

- **Zero-Sheet Dependency:** Eliminates reliance on Google Sheets. All data is persisted in a relational PostgreSQL database to have complete freedom over how we move data around.
    
- **Database-First Design:** Centralized truth for all tournament data (Players, Teams, Matches, Maps).
    
- **Redundant Score Importing:** Parsing for existing CSV scripts (e.g., [LeoFLT's qualifier script](https://gist.github.com/LeoFLT/2a7e0c3c201a327f022aa5b61b679d3f)) for private runs and a more native one that makes use of osu-api to parse a JSON file. This is enough for our usecase.

- **Qualifiers Automation:** Fully autonomous lobby management for qualifier lobbies (Room creation, map cycling, timer management).
    
- **Elimination Automation:** State-machine based logic for Head-to-Head matches. Handles **Pick/Ban phases**, **Best-Of logic**, **Tiebreaker enforcement**, and **Win Conditions** without human intervention.

- **It is just IRC!:** There's no need to use the auto-refereeing functions, you can use it like a normal IRC client

- **Panic Protocol:** Built-in fail-safe mechanisms allowing human referees to instantly override automation in case of edge cases or disputes (`!panic` / `>panic_over`).

- **Seamless Integration with Discord:** Bi-directional communication. Control matches, receive live logs, and manage player notifications directly from a dedicated Discord thread.
    
- **Dynamic Match Management:** Since we dont have Google Sheets anymore, most of the bracket management is done through Discord and Adminer. The discord part is done here and is often enough, although we recommend to setup adminer to get full control.

- **Active Development:** Have you noticed something going wrong? Post it over on the Issues page or let me know via Discord! 

# Limitations

- **1v1 only:** We are only targetting 1v1 at the moment due to our current database schema. We are not planning to change this in the near future unless we have a demand for it.

- **Usage of osu display names for some things:** Due to the way I do some stuff, a name change can break some stuff, so always make sure to keep it updated

- **Rate limit:** Discord has a heavy rate limit that can be a little annoying. I have some workarounds in mind but I don't like how they look

- **Javier Tebas Medrano:** (ES specific) LaLiga blocking cloudflare ip's could be a potential issue, but as this affects pretty much everything else in the internet if you are located in Spain, I feel like the best way forward is to host this on a VPS somewhere where the justice system is not a fucking joke

# Responsible AI usage declaration
AI has been used during the development of this manager. Here are all the segments where it has been used:

- `OsuApiMatchImporter.cs`: In order to accurately match LeoFLT's parsing script, AI guidance has been used in order to make sure that the translation from javascript (language that I don't know) is exact.

- Some .csv parsing snippets have also been done thanks to AI guidance, mainly because it is my first time dealing with these kind of files

- My shitty regex has been tidied up by AI

- AI has been used in order to solve my doubts when using Google's Constraint Problem Solver tool, because this is also a first in this project

- The original README.md (now gone) was reviewed by AI. As I've said, now it is gone in favor of this wiki where I've written everything down without AI

If something doesn't show up here, you can suppose that it was made by me or a contributor. If you think something is off and it was made by AI and it is not here, please let me know so I can actually review that code and if it is the case, add it here. Regarding contributions, I'd prefer if AI usage is also declared beforehand because it makes my task easier because I know where to look out for hallucinations and stuff