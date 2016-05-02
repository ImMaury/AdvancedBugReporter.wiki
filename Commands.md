N.B. **bold parameters** are obligatory.

| Command | Parameters | Description | Example |
| --- |  --- | --- | --- |
| /reportbug | **[text]** |Sends a new bug report | /reportbug The server is laggy! |
| /reportlist | | Shows stored bug report(s) |
| /reportdel | **[selector]** [value1] [value2] [...] | Deletes bug report(s) by a selector | /reportdel player Im_Maury |
| /reporttp | **[ID]** | Teleports to a bug report's location | /reporttp 1 |
| /reporthelp |  | Shows useful information about the plugin |

## Available selectors

| Selector | Description | 
| --- |  --- | --- |
| id | Selects a report by ID. IDs are unambiguous identification numbers shown by the command /reportlist in brackets, preceded by an asterisk. The first report always has ID "0"  | 
| player | Selects report(s) by player name |
| all | Selects all reports |