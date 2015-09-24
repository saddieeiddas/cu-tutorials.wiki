This will describe the currently known REST API endpoints for Camelot Unchained and any useful information related to each.

## General Game-Wide Information
### Banners
This endpoint includes all banners which are displayed by the patcher.
> http://hatchery.camelotunchained.com:8000/api/banners

Notes:
 * It appears that the patcher always uses 'hatchery' as the server for obtaining these banners.

***

### EmailLogin
This endpoint allows logging in to the CSE API in order to obtain a login token.
> https://api.citystateentertainment.com/Account/EmailLogin

Notes:
 * The 'email' and 'password' POST parameters must be supplied when accessing this endpoint.

***

### Servers
This endpoint includes all servers currently online for a particular channel.
> http://api.citystateentertainment.com:8001/api/servers?channelID=[channel]

Notes:
 * Replace [channel] with the number for the correct channel (Hatchery = 4, Wyrmling = 10).

***
## Static Game Information
### Abilities
This endpoint includes all available abilities and the properties for each ability.
> http://hatchery.camelotunchained.com:8000/api/abilities

Notes:
 * Replace hatchery with the name of the server (e.g. 'wyrmling').

### Attributes
This endpoint includes statistics for each attribute type.
> http://hatchery.camelotunchained.com:8000/api/game/attributes

Notes:
 * Replace hatchery with the name of the server (e.g. 'wyrmling').

### Banes
This endpoint includes all available banes and their statistics.
> http://hatchery.camelotunchained.com:8000/api/game/banes

Notes:
 * Replace hatchery with the name of the server (e.g. 'wyrmling').

### Boons
This endpoint includes all available boons and their statistics.
> http://hatchery.camelotunchained.com:8000/api/game/boons

Notes:
 * Replace hatchery with the name of the server (e.g. 'wyrmling').

### Factions
This endpoint includes all available factions and their base statistics.
> http://hatchery.camelotunchained.com:8000/api/game/factions

Notes:
 * Replace hatchery with the name of the server (e.g. 'wyrmling').
 * Currently also includes all archetypes and their base statistics.

### Races
This endpoint includes all available races and their base abilities (bandage).
> http://hatchery.camelotunchained.com:8000/api/game/races

Notes:
 * Replace hatchery with the name of the server (e.g. 'wyrmling').

### BuildingBlocks
This endpoint includes all available building block types.
> http://hatchery.camelotunchained.com:8000/api/buildingblocks

Notes:
 * Replace hatchery with the name of the server (e.g. 'wyrmling').

***
## Server Specific Information
### Characters
This endpoint includes all characters associated with a loginToken on a particular server.
> https://hatchery.camelotunchained.com:4443/api/characters?loginToken=[token]

Notes:
 * Replace hatchery with the name of the server (e.g. 'wyrmling').
 * Replace [token] with a login token obtained via the EmailLogin API.

***

### ControlGame
This endpoint includes all data related to the currently running control game on a particular server. This includes the current score, the game state, the time left, and capture information for each control point.
> http://hatchery.camelotunchained.com:8000/api/game/controlgame

Notes:
 * Replace hatchery with the name of the server (e.g. 'wyrmling').

***

### CraftedAbilities/Components
This endpoint includes all available ability components.
> http://hatchery.camelotunchained.com:8000/api/craftedabilities/components

Notes:
 * Replace hatchery with the name of the server (e.g. 'wyrmling').

***

### CraftedAbilities/Defaults
This endpoint includes all default abilities for each character type.
> http://hatchery.camelotunchained.com:8000/api/craftedabilities/defaults

Notes:
 * Replace hatchery with the name of the server (e.g. 'wyrmling').

***

### Kills
This endpoint includes a kill history on a particular server.
> http://hatchery.camelotunchained.com:8000/api/kills?start=[start time]&end=[end time]

Notes:
 * Replace hatchery with the name of the server (e.g. 'wyrmling').
 * The 'start' parameter is optional. When using this parameter, replace [start time] with an ISO date formatted string (YYYY-MM-DDTHH:MM:SSZ).
 * The 'end' parameter is optional. When using this parameter, replace [end time] with an ISO date formatted string (YYYY-MM-DDTHH:MM:SSZ).

***

### PatchNotes
This endpoint includes the patch notes for a particular server.
> http://hatchery.camelotunchained.com:8000/api/patchnotes

Notes:
 * Replace hatchery with the name of the server (e.g. 'wyrmling').

***

### Players
This endpoint includes the count of online players in each faction for a particular server.
> http://hatchery.camelotunchained.com:8000/api/game/players

Notes:
 * Replace hatchery with the name of the server (e.g. 'wyrmling').

***

### SpawnPoints
This endpoint includes the location of each faction's main spawn point (home base).
> http://hatchery.camelotunchained.com:8000/api/game/spawnpoints

Notes:
 * Replace hatchery with the name of the server (e.g. 'wyrmling').

***

### ScheduledEvents
This endpoint includes all events scheduled for a particular server.
> http://hatchery.camelotunchained.com:8000/api/scheduledevents

Notes:
 * Replace hatchery with the name of the server (e.g. 'wyrmling').

***
## Character Specific Information
### CraftedAbilities
This endpoint includes all player crafted abilities for a particular character.
> https://hatchery.camelotunchained.com:4443/api/craftedabilities

Notes:
 * Replace hatchery with the name of the server (e.g. 'wyrmling').
 * Must include POST parameter 'loginToken' with a valid login token.
 * Must include POST parameter 'characterID' with a valid character ID (obtained via Characters API).

***
# Postman
The above endpoints are also saved to a Postman collection. To view these endpoints in Postman:
 1. ​Go to: https://www.getpostman.com
 2. Create an account, install the Chrome app, and log in.
 3. Within the Postman Chrome app, click the 'Import' button at the top.
 4. Select 'Download From Link' and enter: https://www.getpostman.com/collections/9be82cd77c3a079c9f7a

​You should now have a list of all the currently available REST API endpoints in the navigation bar on the left. If you select one, you'll see a brief description, the URL to the API, and you can click 'Send' to view the current content of that API.