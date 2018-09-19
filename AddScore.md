| Mandatory  | Headers |
| ------------- | ------------- |
| Syntax  | `AddScore(bool ?, integer amount)`  |
| Returns  | Null  |
| Library  | Game  |
| Core  | Game  |

### Description:
Adds score that you can see in dlc's (Amount includes a hidden decimal place, so "10000" is "100.00")
### Example:	
~~~~ lua
game.game:AddScore(true, 10000)
~~~~ 