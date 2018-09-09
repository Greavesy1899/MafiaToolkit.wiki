# Introduction:
(This was originally over at [Mafia Scene](http://mafiascene.com/), but no longer exists on the website. So all credit goes to the original modders who documented all of this information. I've improved the documentation with the knowledge I have learnt over the past few months.

The "Illusion Engine" uses an extremely powerful and robust programming language called "LUA" for it's scripts. When you unpack vanilla SDS archives, you will see they are compiled. You will require a program called "unluac" to decompile them, do not use "LUA Viewer" as it does not decompile very large scripts. You should still be careful as "unluac" cannot fully decompile them, and the scripts will require manual editing to get working.

The documentation is listed alphabetically first by core library, then by library and finally by functions.

## AI Library:
Responsible for controlling character AI and is divided into sub-libraries.
### Police:
* SetDensity
* SetDensityMax
* ClearKnownCars

## Game Library:
The game library is divided into many sub-libraries
### CameraManager:
* GetPlayerMainCamera
* SetSensitivityMultiplier
* SimpleShake
### Datastore:
* ClearTemporaryVariables
* DelVaraible
* GetBool
* GetGuid
* GetNumber
* GetString
* GetVariableType
* GetVector
* IsVariableExist
* IsVariableTemporary
* SetBool
* SetGuid
* SetNumber
* SetString
* SetVariableTemporary
* SetVector
### EntityWrapper:
* GetEntityByName
### Game:
* AddScore
* AtsSignal
* AwardDLCMedal
* AwardMedal
* ChangePlayerModel
* ChangePlayerModelByShopID
* CreateAmmoActorAction
* CreateBlocker
* CreateCleanEntity
* CreateFoodActorAction






