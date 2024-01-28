# Your First Maru Funkin Modpack
For what this engine doesn't have it does have a very useful tool for starting new mods   
when you are in the `main menu` and press `7` you get sent to the modpack creation tool   
this state allows you to create a modpack folder with all of the folders that you need to make it   

we are gonna be describing what each # of these boxes do 

The 3 text boxes can be described as 
1. The folder name that your mod is going to be created in
2. Your mods name
3. The description of your mod

There is also 2 more switch boxes that you can turn on/off   
these boxes do   
1. at the moment I have 0 clue what global mods do   
2. Hides the base game weeks that are built into the build

after you have went through this and is happy with what you have typed you can press `Create Folder` on the bottom right to finalize it 

![Funkin_Clk4c3XBUY](https://github.com/BlueColorsin/Maru-Funkin-Wiki/assets/76269429/761d1ec4-38bb-4e8d-94df-5c4d82f2ae8b)
***
# Modpack Extras 

this generates a modpack with all of the folders that you need to start along with a json folder called `mod.json`   
the file contains all of the data that you inputted before and some extra   

```json
{
	"description": "Get silly on a friday night yeah",
	"title": "Template Mod",
	"icon": "icon",
	"hideBaseGame": false,
	"apiVersion": 0,
	"global": false
}
```
`icon` is the path for the image that you are using and is located in root of your mod folder `template-mod/`   
if you want to change the directory of this image you can add `"image/"` before the name of the icon to change where it is located   
the mod icon itself size needs `250x250` btw   

![explorer_37HSUE1S7t](https://github.com/BlueColorsin/Maru-Funkin-Wiki/assets/76269429/24fde5c7-2bab-440b-8e52-a44f4ec0101f)