# Preface
All commands and command related permissions are changeable! All what follows are the default settings!<br>
<b>Tip: If only one permission should be forgiven for a permission group, to make everything a bit easier, you can set this in commands.yml for all commands. So you save work. Just drag the yml over to the other servers.</b>

# Meaning of characters
Commands always use characters to describe states. Here follows therefore a list to the understanding.
* [] = argument is optional
* <> = argument must be used
* [<> <> []] = argument row is optional, however if used argument 1 and 2 are obligatory, argument 3 is further optional
* <[] <>> [] [] = argument array is mandatory, however if 2 arguments are specified, the 1 argument is no longer optional.

# Commands
|usage|description|
|---------|---------|
|/afkr [page number]|Displays all basic commands|.
|/afkr bypass|Toggles whether to always be counted as not afk.|
|/afkr convert|Converts old database entries to build 8.|
|/afkr counttime &lt;days&gt; [player]|Counts all times in a given period.|
|/afkr counttimeperm &lt;days&gt; &lt;permission&gt;|Counts all players with this permission, colored by active game time and shows their times. Equipped with ClickEvent (/afkr counttime) and Hover. **Attention! Command can be executed only once at a time because of its complexity. As long as this command is in execution, no other can execute it.|
|/afkr getafk|Show all afk players on the network.|
|/afkr gettime &lt;days&gt; [players]|Sums up and displays the times for the last days.|
|/afkr time &lt;player&gt;|Displays the total values of the player.|
|/afkr top|intermediate command|
|/afkr top onlinetime &lt;page count&gt;|Displays the top list for active playing time, 10 places per page.|
|/afkr top alltime &lt;pagenumber&gt;|Displays the top list for all playing time, 10 places per page.|
|/afkr top afktime &lt;pagecount&gt;|Displays the toplist for inactive playing time, 10 places per page.|
|/afkr vacation [[player name] \or/ &lt;&lt;MM.yyyy&gt; &lt;HH:mm&gt;&gt;]|Indicates either if you yourself or the specified player is on vacation or you put yourself on vacation. Example: 05.04.2021 15:00 *In words the 5th of April 2021 Fifteen o'clock*|
|/afk|Toggles the afk state.|