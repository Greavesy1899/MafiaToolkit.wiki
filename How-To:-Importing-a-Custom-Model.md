# Introduction:
To import a custom model, you will need a modelling package which can export a model to the FBX format. To use this guide, you will need an FBX exporter. A few examples are: 3DS Max, Blender, or Maya. This tutorial will not be a 3D guide and only includes the steps to make the model "import-ready" for the Map Editor using the 'Blender' modelling package.

# Step 1:
The structure of the model needs to follow specific rules or will fail to be imported correctly into the map editor. If you export a model using the map editor, you can view this structure in your preferred modelling package. 

![Structure](https://i.gyazo.com/41ef38f863d3f37ac8e8447655dbd56d.png)

The root of the structure is the desired model name, which is also used for the Vertex and Index Buffer names so this **has** to be unique! M2FBX uses the children of this node to create the SingleMesh for the Mafia II engine. 'LOD0' is mandatory; if this does not exist then M2FBX will crash. 'LOD1' is optional, and is used if you require a low poly model.

![UV & Colour Info](https://i.gyazo.com/79eab97daef5e385941cd7c853d5e77e.png)

For enabling different vertex information in the Mafia II engine, modellers are required to rename their UV Maps and Vertex Colour Maps so M2FBX can acknowledge them and allow the Map Editor to use the available data and save correctly. The table below details the available attributes used by Mafia II. Even though this data is present, the assigned material may need to be modified to use the attribute data.

| Vertex Attribute  | Required Name  | Uses | Supported  |
|---|---|---|---|
| Diffuse Mapping  | DiffuseUV  | For Material Mapping  | Yes |
| UV0 Mapping  | UV0 | Unknown; Cars Maybe?  | Yes |
| UV1 Mapping  | UV1 | Unknown; Cars Maybe?  | Yes |
| OM/AO Mapping | OMUV | Used for the OM/AO Maps assigned to SingleMeshes  | Yes |
| Vertex Colour 0 Mapping  | ColorMap0  | Unknown; Used for Trees  | Yes |
| Vertex Colour 1 Mapping  | ColorMap1  | Unknown; Used for Trees  | Yes |
| Bounding Box Coefficients | ??? | Unknown; Used for Trees | No |
| Damage Groups | ??? | CrashObjects/Destructibles | No |
| Blend/Bone Data | ??? | Pedestrians, Cars and Weapons | No |

![Materials](https://i.gyazo.com/eccfd6bbdffa861873c78be9bb1f37fc.png)

When dealing with materials, no textures need to be assigned. Just the name of the material (which can be found in defaultXX.mtl) and the selected faces on the model. If this data is not present, then M2FBX will struggle to convert the model for the Map Editor to use. 

Once you are ready, you can export the model ready for the next step.

# Step 2:
![Selecting the correct Frame Type](https://i.gyazo.com/d3e5d19970e11f1bbe8642df33b3c67f.png)

Open the Toolkit, unpack the chosen SDS and open the Map Editor by opening the 'FrameResource_X.fr' by using the Game Explorer. To begin importing, find the 'Create' drop down menu and find 'Add...'. You will find the menu pictured above; Select SingleMesh and name the frame. This can be the same as the name stored in the mesh, or something else. Press begin to continue the importing system. Select your model (FBX or M2T) and proceed.

# Step 3:
![Selecting the vertex attributes](https://i.gyazo.com/446c6fca9f16756d41a3a8686488961f.png)

At this stage, you can enable with vertex attributes to store in the buffers. The disabled check boxes mean the vertex attribute is not present in the model selected. The enabled check boxes which are not ticked mean they will not be imported. Enabled check boxes which are ticked will be imported. To proceed, press Continue. This step will be repeated for the number of LODs stored in the model. 

# Step 4:
![Model is present](https://i.gyazo.com/ee486aeca60736d844284dc16ce18451.png)

If no errors occur, then the model will be visible in the Map Editor at the origin. (0, 0, 0). You can edit the transform of the model by selecting the 'Edit Transform' tab. To make sure the game acknowledges the new model, you will need to update the parents for the frame. This can be done by right-clicking on the frame in the 'Scene Outliner' panel, clicking 'Frame Actions' and updating the parents. The parent system for Frames is a little complicated. Parent 2 should reference a scene or the root of the Actor frame, while Parent 1 should be used only if it need to be a nested child or an Actor frame. If your model uses new materials, you will need to add them into the material libraries and then add the textures into the SDS archive. 

# Troubleshooting Tips:

If you are struggling with importing models, join the discord or create a new issue and upload the model you attempted to import. 