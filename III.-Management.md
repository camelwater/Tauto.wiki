>Commands used to manage tournaments; can only be used by users with `MANAGE_SERVER` permissions

#

```
,open [registrationChannel] [sheetsID] (selfRating=False) (format=single) (seeding=True) (bracket=True) 
```
ex. `open #reg-channel HFjlk123hasd1982kjhasd81dDDa` - opens a seeded, single-elimination bracket tournament for registration in #reg-channel

Opens a tournament for registrations. Players will be able to register for the tournament by using registration commands in the `registrationChannel`, which can either be the channel name or the channel ID. The bot will format the Google Sheets provided by creating to worksheets, a `Registration` sheet and a `Results` sheet. 

#

```
,close
```
Closes the tournament registrations. Must be done before a tournament can be started.

#

```
,start (sheetsID) (args)
```
Begins the tournament with the player registrations, and generates either the the first round or the preliminary round, if necessary. If you want to skip the registration process (ie. you already have a Google Spreadsheet with all the player registrations), you can provide the same arguments that `,open` takes; this will start a tournament immediately, skipping player registrations.

#

```
,advance [player]
<...>
```
ex. 
```java
// advances players "player" and [2] to the next round
,advance 
player
2
``` 

Advances the given players to the next round. The `player` parameter can either be the player's number, the player's name, or the player's Discord user ID. If the player was `forceregister`ed then you cannot use a Discord ID (obviously).

#

```
,next
```
Generates the next round's matches with the players that were advanced. 

#

```
,status
```
Shows the current round's status: which matches have finished and which matches are still in progress.

#

```
,results (roundNum=last)
```
Shows a round's results, defaulting to the last completed round.

#

```
,finish
,reset
```
Finishes the tournament if a winner has been declared, or resets the tournament if a winner hasn't yet been declared. They are the same command, so if you `reset` after a winner has been declared, it will function the same as if you did `finish`.

#

```
,sheet
```
Provides a link to the Google Spreadsheet associated with the tournament.
