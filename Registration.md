## Registration Commands
>commands used by players to register for tournaments


```
,register [name] (rating)
```
ex. `,register camelwater 1000` - registers yourself for the tournament as "camelwater" with a rating of 1000

Registers yourself for a tournament. The rating parameter will only be used if the tournament organizer has allowed self-ratings. The player registration is written to the Google spreadsheet that the tournament organizer provided to the bot.

#

```
,drop
```
ex. `,drop` - unregisters yourself from the tournament

Drops yourself from a tournament. The player registration on the Google spreadsheet is removed.

#

```
,forcereg
```
ex. `,fr camelwater2` - registers a player named "camelwater2" for the tournament with no rating

Registers a player for a tournament and adds their registration to the Google spreadsheet. This command can only be used by the tournament organizer or anyone who has `MANAGE_SERVER` permissions, and should be used in cases where a player can't register for the tournament themselves. Keep in mind that since this is an overriding command, it should be used only if absolutely necessary, since if you want to remove the registration at some point you will have to do that yourself manually on the Google spreadsheet.