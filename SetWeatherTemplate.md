| Mandatory  | Headers |
| ------------- | ------------- |
| Syntax  | `SetWeatherTemplate(string name)`  |
| Returns  | Null  |
| Library  | GFX  |
| Core  | Game  |

### Description:
Sets the weather template
### Example:	
~~~~ lua
game.gfx:SetWeatherTemplate("DTFreerideNight")
~~~~ 

### Weather templates:	
#### Summer:
| Name | Time | Period | Weather |
| ------------- | ------------- | ------------- | ------------- | 
| DT_RTRclear_day_night | 00:00 | SUMMER | CLEAR |
| DT07part04night_bordel | 00:00 | SUMMER | CLEAR |
| DT_RTRrainy_day_night | 00:00 | SUMMER | RAINING |
| DTFreerideNight | 01:00 | SUMMER | CLEAR |
| DT10part03Subquest | 01:00 | SUMMER | FOGGY |
| DT14part11 | 02:00 | SUMMER | CLEAR |
| DT_RTRfoggy_day_night | 02:00 | SUMMER | FOGGY |
| DT11part05 | 02:00 | SUMMER | CLEAR |
| DT_RTRclear_day_early_morn1 | 04:00 | SUMMER | CLEAR |
| DT_RTRfoggy_day_early_morn1 | 04:00 | SUMMER | FOGGY |
| DT_RTRrainy_day_early_morn | 04:00 | SUMMER | RAINING |
| DT_RTRclear_day_early_morn2 | 06:00 | SUMMER | CLEAR |
| DT_RTRrainy_day_morning | 07:00 | SUMMER | RAINING |
| DT_RTRclear_day_morning | 09:00 | SUMMER | CLEAR |
| DT_RTRfoggy_day_morning | 09:00 | SUMMER | FOGGY |
| DT11part01 | 10:00 | SUMMER | FOGGY |
| DTFreeRideDay | 10:00 | SUMMER | CLEAR |
| DT06part03 | 10:00 | SUMMER | CLEAR |
| DTFreeRideDayRain | 10:00 | SUMMER | RAINING |
| DT_RTRfoggy_day_noon | 10:00 | SUMMER | FOGGY |
| DT06part01 | 11:00 | SUMMER | RAINING |
| DT07part01fromprison | 11:00 | SUMMER | CLEAR |
| DT13part01death | 11:00 | SUMMER | CLEAR |
| DT09part1VitosFlat | 11:00 | SUMMER | CLEAR |
| DT06part02 | 11:00 | SUMMER | FOGGY |
| DT11part02 | 11:00 | SUMMER | FOGGY |
| DT_RTRclear_day_noon | 11:00 | SUMMER | CLEAR |
| DT07part02dereksubquest | 12:00 | SUMMER | CLEAR |
| DT08part01cigarettesriver | 12:00 | SUMMER | CLEAR |
| DT09part2MalteseFalcone | 12:00 | SUMMER | CLEAR |
| DT14part1_6 | 12:00 | SUMMER | CLEAR |
| DT_RTRrainy_day_noon | 12:00 | SUMMER | RAINING |
| DT_RTRfoggy_day_afternoon | 12:00 | SUMMER | FOGGY |
| DT_RTRclear_day_afternoon | 13:00 | SUMMER | CLEAR |
| DT10part02Roof | 13:00 | SUMMER | CLEAR |
| DT09part3SlaughterHouseAfter | 13:00 | SUMMER | CLEAR |
| DT10part02bSUNOFF | 13:00 | SUMMER | CLEAR |
| DT_RTRrainy_day_afternoon | 13:00 | SUMMER | RAINING |
| DT09part4MalteseFalcone2 | 14:00 | SUMMER | CLEAR |
| DT15 | 14:00 | SUMMER | RAINING |
| DT08part02cigarettesmill | 15:00 | SUMMER | CLEAR |
| DT12_part_all | 15:00 | SUMMER | CLEAR |
| DT15_interier | 15:00 | SUMMER | FOGGY |
| DT15end | 15:00 | SUMMER | RAINING |
| DT13part02 | 16:00 | SUMMER | CLEAR |
| DT_RTRclear_day_late_afternoon | 17:00 | SUMMER | CLEAR |
| DT01part01sicily_svit | 17:00 | SUMMER | CLEAR |
| DT_RTRfoggy_day_late_afternoon | 17:00 | SUMMER | FOGGY |
| DT_RTRrainy_day_late_afternoon | 17:00 | SUMMER | RAINING |
| DT11part03 | 17:00 | SUMMER | RAINING |
| DT08part03crazyhorse | 18:00 | SUMMER | CLEAR |
| DT07part03prepadrestaurcie | 18:00 | SUMMER | CLEAR |
| DT_RTRrainy_day_evening | 18:00 | SUMMER | RAINING |
| DT05part06Francesca | 19:00 | SUMMER | CLEAR |
| DT10part03Evening | 19:00 | SUMMER | CLEAR |
| DT14part7_10 | 19:00 | SUMMER | CLEAR |
| DT_RTRfoggy_day_evening | 19:00 | SUMMER | FOGGY |
| DT11part04 | 19:00 | SUMMER | RAINING |
| DT_RTRclear_day_evening | 20:00 | SUMMER | CLEAR |
| DT08part04subquestwarning | 22:00 | SUMMER | CLEAR |
| DT01part02sicily | 22:00 | SUMMER | FOGGY |
| DT_RTRclear_day_late_even | 23:00 | SUMMER | CLEAR |
| DT_RTRfoggy_day_late_even | 23:00 | SUMMER | FOGGY |
| DT_RTRrainy_day_late_even | 23:00 | SUMMER | RAINING |


#### Winter:
| Name | Time | Period | Weather |
| ------------- | ------------- | ------------- | ------------- | 
| DTFreeRideNightSnow | 00:00 | WINTER | CLEAR |
| DT04part02 | 00:00 | WINTER | CLEAR |
| DT05part01JoesFlat | 09:00 | WINTER | CLEAR |
| DT03part01JoesFlat | 10:00 | WINTER | CLEAR |
| DTFreeRideDaySnow | 11:00 | WINTER | CLEAR |
| DT05part02FreddysBar | 12:00 | WINTER | CLEAR |
| DT05part04Distillery | 13:00 | WINTER | FOGGY |
| DT04part01JoesFlat | 13:00 | WINTER | FOGGY |
| DTFreeRideDayWinter | 13:00 | WINTER | CLEAR |
| DT02part01Railwaystation | 15:00 | WINTER | CLEAR |
| DT05part03HarrysGunshop | 15:00 | WINTER | CLEAR |
| DT05part05ElGreco | 15:00 | WINTER | FOGGY |
| DT02part02JoesFlat | 16:00 | WINTER | CLEAR |
| DT03part02FreddysBar | 16:00 | WINTER | FOGGY |
| DT02part04Giuseppe | 17:00 | WINTER | CLEAR |
| DT02part03Charlie | 17:00 | WINTER | FOGGY |
| DT05Distillery_inside | 18:00 | WINTER | FOGGY |
| DT02part05Derek | 21:00 | WINTER | CLEAR |
| DT02NewStart1 | 22:00 | WINTER | CLEAR |
| DT03part03MariaAgnelo | 22:00 | WINTER | CLEAR |
| DT02NewStart2 | 23:00 | WINTER | CLEAR |
| DT03part04PriceOffice | 23:00 | WINTER | CLEAR |