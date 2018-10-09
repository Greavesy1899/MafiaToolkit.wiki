# Introduction
Fow now, this is a temporary guide on this currently workflow. To use this guide, you will need an FBX exporter, which can supprt these settings: (The model needs to be triangulated and need to have "Split per vertex normals" and saved as ASCII).

![FBX options](https://images-ext-2.discordapp.net/external/tUuwLDDTUHMyC1XzLQhaIzVRYMBSREP-NJW3ntV8-cQ/%3Fwidth%3D712%26height%3D676/https/media.discordapp.net/attachments/464158725079564303/498226814326669312/unknown.png?width=570&height=541)

# Step 1
First of all, open up the "Frame Resource Editor", of your chosen SDS archive. Once it has loaded, you should see a dropdown button named "Tools". Open the dropdown and click "Add SingleModel". It should look like this in the editor:

![Load Model Option](https://i.gyazo.com/0deb224af5744bc593e3c470b9c926ed.png)

A message box will open; choose yes, select your fbx file and the importer tool should load the model. If an error occurs, create an issue or PM "Greavesy" on the discord server.

# Step 2
![New Model](https://i.gyazo.com/59be20911047334f563cb1fc2fe189a0.png)

With your new model loaded, find it and select it. The right panel should load with the Frame's data; The matrix holds the rotation and the position. You need to modify this to change its position ingame. Once you've done editing the settings, right click on the model on the tree panel on the left, and click "Update Parents". Click one of the scenes and reload the program. Your model should be ingame. If your model uses new materials, you will need to add them into the material libraries and then add the textures into the SDS archive. 