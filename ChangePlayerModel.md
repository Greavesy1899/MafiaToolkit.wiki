| Mandatory  | Headers |
| ------------- | ------------- |
| Syntax  | `ChangePlayerModel(string ModelName, integer colorId)`  |
| Returns  | Null  |
| Library  | Game  |
| Core  | Game  |

### Description:
Changes the player model, all player models are located in the FrameNameTable from the players file
### Example:	
~~~~ lua
game.game:ChangePlayerModel("VITUKL", -1)
~~~~ 
**Note: **Before changing the player model, you need to lock the player's position