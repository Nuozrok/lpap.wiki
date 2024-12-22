<!---
Note to editor
Please be mindful to be self consistent with the wiki
Copy/Paste the template below to add a command
Please update the #Contents section
Please retain alphabetization
--> 

<!---
## COMMAND
COMMAND DESCRIPTION

### Arguments 
`ARG 1` ARG 1 DESCRIPTION
<br> `ARG 2` ARG 2 DESCRIPTION
-->

# Contents
1. [Music](#Music)
    1. [forward](#forward)
    2. [jump](#jump)
    3. [leave](#leave)
    4. [loop](#loop)
    5. [move](#move)
    6. [pause](#pause)
    7. [play](#play)
    8. [queue](#queue)
    9. [remove](#remove)
    10. [resume](#resume)
    11. [rewind](#rewind)
    12. [seek](#seek)
    13. [shuffle](#shuffle)
    14. [skip](#skip)
    15. [stop](#stop)

2. [DOTA](#DOTA)
    1. [dotarefreshcache](#dotarefreshcache)
    2. [dotawhentoend](#dotawhentoend)

3. [DEADLOCK](#DEADLOCK)
    1. [deadlockaddaccount](#deadlockaddaccount)
    2. [deadlockpatchnotes](#deadlockpatchnotes)
    3. [deadlockrefreshcache](#deadlockrefreshcache)
    4. [deadlockstats](#deadlockstats)
    5. [hayes](#hayes)

5. [Utility](#Utility)
    1. [help](#help)
    2. [pictureofday](#pictureofday)
    3. [ping](#ping)
    4. [server](#server)
    5. [test_pagination](#test_pagination)
    6. [user](#user)

# Music
## forward
Skip forward in time for the currently playing song.

### Arguments
`duration` Integer number of seconds to skip forward. Minimum value 1.

## jump
Skip forward in the music queue to a specified position.

### Arguments
`position` The integer position in the queue to skip to. Minimum value 1.

## leave
Clear the queue, akin to [stop](#stop), and force the bot to disconnect from the voice channel.

## loop
Toggle the looping mode of the music queue.

### Arguments
`mode`
* `Disabled ❌` Disables looping in the queue. Songs will play sequentially in the order they appear in [queue](#queue).
* `Single Track 🔂` The currently playing song will continually play upon completion.
* `Queue 🔁` When the queue is completed, each track will play again in the same sequence.

## move
Move a specified song to a different position in the queue.

### Arguments
`origin` Integer position in the queue of the song to be moved. Minimum value 1.
<br> `destination` Integer position in the queue to relocate the selected song. Minimum value 1.

## pause
Pause the music player. The queue is unchanged. Can be resumed again via [resume](#resume).

## play
Add audio to the music queue. Can extract audio from [more than 900 websites](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md). If a link is not provided, then the bot will search YouTube.

### Arguments
`query` Resolvable URL or phrase to search YouTube for video results. If a URL cannot be resolved, then the first 10 YouTube search results are returned for selection. At this point, the search can be cancelled or confirmed using discord button interactions. 

## queue
Print the music queue. Lists the currently playing song, video thumbnail (if available), total queue length, the next 10 songs in the queue, the [loop mode](#loop), and whether playback is [paused](#pause) (⏸️) or playing (▶️). If there are more than 10 songs next in the queue, the message will be split into several pages which can be flipped through using button interactions.

## remove
Remove a particular song from its position in the queue.

### Arguments
`origin` The position of the song that is to be removed from the queue.

## resume
Resume the music player which has been paused via [pause](#pause).

## rewind
Skip backward in time for the currently playing song.

### Arguments
`duration` Integer number of seconds to skip backward. Minimum value 1.

## seek
Set the playback position to a particular time in the currently playing song. Unit conversions are done automatically.

### Arguments
`s` Integer number of seconds to move the playback time to. Minimum value 1. No maximum value. 
<br> `m` (optional) Integer number of minutes to move the playback time to. Minimum value 1. No maximum value. 
<br> `h` (optional) Integer number of hours to move the playback time to. Minimum value 1. No maximum value.


### Example Usage
using the format hh:mm:ss

> /seek `s` 4

Sets the playback time to 00:00:04, or 4 seconds from the start.
> /seek `s` 322

Sets the playback time to 00:05:22, or 322 seconds from the start.
> /seek `m` 4

Sets the playback time to 00:04:00, or 240 seconds from the start.
> /seek `h` 2 `m` 32 `s` 12

Sets the playback time to 02:32:12, or 9132 seconds from the start.
> /seek `h`1 `m` 823 `s` 72

Sets the playback time to 14:44:12, or 53,052 seconds from the start.

## shuffle
Changes the position of each song in the queue at random.

## skip
Skip the currently playing song. Plays the next song in the queue if there is one.

## stop
Stop playing music and clear the queue.

# DOTA

## dotarefreshcache
Retrieves latest data from [opendota](https://www.opendota.com/) API. This should be run each time the bot is refreshed or when a major gameplay update is published. When a new hero is released, for example.

## dotawhentoend
Compares the win rate of a hero for games which are above average match length to games which are below the average match length. Match lengths are sampled from professional matches and aggregated in 5 minute bins.

### Arguments
`hero` The name of the hero whose winrate will be analyzed. This argument only accepts specific values which are automatically suggested as you type the name of a [dota hero](https://www.opendota.com/heroes).

# DEADLOCK

## deadlockaddaccount
Used to Tell the Deadlock Bot what Steam Profiles correspond to which Username, so that deadlock stats can be grabbed

### Arguments 
`account` Steam Profile URL, containing the steamID3 of the relevant user.  For example, https://steamcommunity.com/profiles/76561198020953635/ for Michael.  Note that for legacy profiles, parsing is not being done, so a website such as https://steamid.io/ may need to be used to convert to the format above

## deadlockpatchnotes
Pull latest patch notes from Deadlock website + a link to see the actual patch notes.  paginated, so keeps track of historical patch notes as well.  If patch note is too large for deadlock API to handle, then there is a link to see the rest of the info on the forums

## deadlockrefreshcache
used to update deadlock hero-level metadata. Run this if a new hero gets added to deadlock, or if details for an existing hero are changed.

## deadlockstats
Analyze recent encounters for the past 30 days between a deadlock player and a certain hero.  Look at # of games played / won, KDA, and average net worth of the hero, and split it up based on who was playing the hero (the player themselves, a teammate, or an enemy).

### Arguments 
`account` the username of an account as obtained from the steam API.  This account data can be refreshed using the /deadlockaddaccount command
<br> `hero` The hero in particular that is to be analyzed.  List of heroes can be refreshed by running /deadlockrefreshcache.

## hayes
loses the game.

# Utility

## help
Links to this page and to the [issue tracker](https://github.com/Nuozrok/lpap/issues).

## pictureofday
Posts an image of Campbell's chicken noodle soup.

## ping
Tests server connection to the bot and the bot's connection to discord API. Bot will reply with 'Pong!' if successful.

## server
Tests server connection to the bot and the bot's connection to discord API. Bot will reply with the server name and number of server members if successful.

## test_pagination
Tests server connection to the bot and the bot's connection to discord API. Bot will reply with multiple pages of Chicken Noodle Soup.


## user
Tests server connection to the bot and the bot's connection to discord API. Bot will reply with the name of the user that issued the command and the date the user joined the server if successful.