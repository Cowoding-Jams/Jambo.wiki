The Working-Area is there for us internal developers to organize everything during the main building phase. It probably won't be interesting to you as someone from the outside.

# Working Rules
If your code is hard to understand please use a comment to summarize. :)  
Use < > for required and [ ] for optional arguments.  
The square brackets may also be used to indicate that this is a placeholder (i.e. [username]).

# ToDo
- The commands always get reregistered because the comparison doesnt work [(code)](https://github.com/Cowoding-Jams/Jambo/blob/main/src/events/ready.ts#L44)
- countryinfo: the query command should have the options for all the string values to select those who start/include/end with the given input

# Ideas/Brainstorming
## Features
- birthday feature
- a welcome message and introduction from the bot for new server members
  - everyone who joins the server gets a message like: "Hey, welcome on Cowoding Jams! My name is ... and I am the brain behind this server." etc. 
- a calculator
  - wolfram alpha queries maybe with `/calculator /wolframAlpha`
  - just simple operations

## Name ideas
- Jam Bot
- Jambo
- Akeon
- Ayle
- Ayde

## Hosting
- root Server, Raspberry Pi (Lucy)

# Functionality
## Poll system 
In chronological order and these are subcommands.

### Proposals
| Input (Syntax)                                  | Description                                                                                                                           | Logic                                                                                    | Output |
| :---------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------ | :--------------------------------------------------------------------------------------- | :----- |
| `/poll newProposal <name> <description> [time]` | register a new proposal with a very short name (something like "pi-day") a description and specified time (i.e. 24h, 5 days, 2 weeks) | storing the proposal with the data (also with the id of the person who used the command) | -      |
| `/poll deleteProposal <name>`                   | deleting a proposal (limited to admins/mods and the original creator of the proposal)                                                 | deleting the database entry                                                              | -      |
|                                                 |                                                                                                                                       |                                                                                          |        |

### Creation
| Input (Syntax)                                                                                                    | Description                                                                                                                        | Logic                                                              | Output                                                            |
| :---------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------- | :---------------------------------------------------------------- |
| `/poll create <pollName> <voting start-end> [jam start-end] [number of votes] [maximum number of options]`        | creating a new poll with the most important details (number of votes defaults to a percentage)                                     | making a new entry in the database with the correct formatted data | overview of the stored data and notice about missing informations |
| `/poll createFromTemplate <pollName> <templateName>`                                                              | creates a new poll with the settings of one of the templates                                                                       | same as above                                                      | same as above                                                     |
| `/poll createNewTemplate <name> [voting start-end] [jam start-end] [number of votes] [maximum number of options]` | creates a new template with the [voting start-end] for example being something like: "next Wednesday to Saturday" (relative dates) | stores the template under the name                                 | summary of everything                                             |
| `/poll editTemplate <name> [voting start-end] [jam start-end] [number of votes]  [maximum number of options]`     | editing a template                                                                                                                 | edits the template internally                                      | summary of the new settings                                       |


### Voting
- limiting the number of votes (if necessary removing unvalid votes and notifing the person)

| Input (Syntax)         | Description                                                       | Logic                                                                                                                                              | Output                                                                      |
| :--------------------- | :---------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------- |
| `"when voting starts"` | reducing the number of proposals to the maximum number of options | only picking a selection of the registered proposals with the following order 1. all new proposals 2. the highest voted from last time 3. the rest | -                                                                           |
| `"when voting starts"` | making the poll available and showing it in a channel             | -                                                                                                                                                  | embed with all the options, the option to vote, the dates (just everything) |
|                        |                                                                   |                                                                                                                                                    |                                                                             |

### Evaluation

| Input (Syntax)       | Description                  | Logic                                                                | Output                                                       |
| :------------------- | :--------------------------- | :------------------------------------------------------------------- | :----------------------------------------------------------- |
| `"when voting ends"` | closing the poll             | storing the winner                                                   | -                                                            |
| `"when voting ends"` | sharing the results          | -                                                                    | Announcing the winner                                        |
| `"when voting ends"` | further planning             | -                                                                    | Asking for a Timeframe for the jam                           |
| `/poll setTime`      | setting the time for the jam | storing the Timeframe and creating the event for when the jam starts | Responding with the timeframe with Unix timestamps to verify |


### Jam
| Input (Syntax)      | Description                                   | Logic | Output                                                                 |
| :------------------ | :-------------------------------------------- | :---- | :--------------------------------------------------------------------- |
| `"when jam starts"` | creating the results channel                  |       | Creating a channel under a category with the name "[jam-name]-results" |
| `"when jam starts"` | moving the old results channel to the archive |       |                                                                        |
| `"when jam starts`  | reminder                                      | -     | message with ping as a reminder that the jam starts soon               |
|                     |                                               |       |                                                                        |

### Administration
| Input (Syntax)       | Description                                                | Logic | Output              |
| :------------------- | :--------------------------------------------------------- | :---- | :------------------ |
| `/poll list <thing>` | lists things like all the stored templates, polls, winners |       | embed with the data |


## Roles
### Color Roles
| Input (Syntax)                      | Description                                        | Logic                                                                                                | Output                                                  |
| :---------------------------------- | :------------------------------------------------- | :--------------------------------------------------------------------------------------------------- | :------------------------------------------------------ |
| `/colorRoles pick <color>`          | selecting a color from all the options             | if there is no role for that color yet create it and check if some role is unused (if yes delete it) | "This fits you great [username] :)"                     |
| `/colorRoles add <name> <colorHex>` | adding a color with its hexadecimal code           | storing that color with its name in a database                                                       | -                                                       |
| `/colorRoles show`                  | creates an overview with all the registered colors | -                                                                                                    | some kind of picture with all the colors and their name |

### Interest Roles
(roles for your favourite programming language, systems etc.)
| Input (Syntax)                      | Description                                                     | Logic                                                                                                   | Output                                                                                                  |
| :---------------------------------- | :-------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------ |
| `/interestRoles pick <name>`        | selecting something from all the options                        | if there is no role for that interest yet create it and check if some role is unused (if yes delete it) | "You currently share that interest with [number of people with that role] people here on the server :)" |
| `/interestRoles add <name> [emoji]` | adding a new entry (with an emoji maybe? idk if thats possible) | storing that interest with its name in a database                                                       | -                                                                                                       |
| `/interestRoles show`               | creates an overview with all the registered colors              | -                                                                                                       | an embed with a list of all the interests                                                               |
|                                     |                                                                 |                                                                                                         |                                                                                                         |

## Other features
### Reminder
| Input (Syntax)                        | Description                                                                                     | Logic                                                   | Output                                                                                                              |
| :------------------------------------ | :---------------------------------------------------------------------------------------------- | :------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------ |
| `/reminder set [relative] [absolute]` | setting a reminder for yourself                                                                 | store the time and the person to remind in the database | date to unix and with the discord time formatter to check if everything worked out + button to delete that reminder |
| `/reminder list`                      | listing all your active reminders with a id or something                                        | -                                                       | list of reminders                                                                                                   |
| `/reminder delete <id>`               | deletes a persons reminder with an id (only the person who created it can delete it and admins) | delete from database                                    | epheramel updated list maybe                                                                                        |

### Birthday feature
| Input (Syntax)                  | Description                                                    | Logic                                                                                | Output                                                  |
| :------------------------------ | :------------------------------------------------------------- | :----------------------------------------------------------------------------------- | :------------------------------------------------------ |
| `/birthday add <date> <person>` | adding a birthday to the list to keep track of                 | checking if that person already has a date assoziated with them and storing the date | feedback with the person and date to check for mistakes |
| `/birthday remove <person>`     | removing a birthday from the list (only the person and admins) | removing the birthday from the database                                              | a feedback output (worked/didn't work)                  |

# Archive
## Core
### Wilsons ideas
- Guidebot https://github.com/AnIdiotsGuide/guidebot (and guidebot class)
  - Simple to use, and modify. Has the basics for what you would want, args. flags and perms for commands, Has the base event handler, command handler and slash command handler (but slash commands are a bit weird.) Also by default includes a db for misc stuff so no setup needed.
- Sapphire https://www.sapphirejs.dev/
  - A well developed framework. A bit more on the complex side of things but has some nicer features, such as better args parsing (read quotes as one arg, arg types, read between x and y args), really nice to use flags (use anywhere, provide data options, have multiple of the same name, disable or enable on a per command basis), custimizable perm system. Handles events and slash (next branch only rn) and chat commands. Code can get a bit complex and might have to install a bunch of modules
- iislander https://github.com/iiow/iislander
  - the event handling is a bit funky, but nothing crazy, Command handling is mediocre (arg parsing only) and no slash command support at all (need to write it yourself).

## Features
### LaTeX
- https://quicklatex.com/ - https://github.com/alvesvaren/QuickLaTeX-bot/blob/master/main.py
- https://latex.codecogs.com/ - https://github.com/piotrmacha/discord-latexbot/blob/master/bot.py
- frog.isima.fr - https://github.com/DXsmiley/LatexBot/blob/master/latexbot.py
- https://rtex.probablyaweb.site/ - https://github.com/DXsmiley/mathbot/blob/316ef663a1dbde9fa21fd5de7d62b0d7f5f80748/mathbot/modules/latex/__init__.py#L172