# Introduction:
This is a tutorial series I'm doing for the benefit of new arrivals who are looking to get started with UE4 and bring some of their dreams to life.

## Please complete the following steps before proceeding
1. You create an EpicGames.com account, download the EpicLauncher, and then install Unreal Engine version 4.21.2.

* [Visit Epic Games, download the Epic Launcher, and then install Unreal Engine version 4.21.2](https://www.unrealengine.com/en-US/eulacheck?state=https%3A%2F%2Fwww.unrealengine.com%2Fen-US%2Ffeed%3FsessionInvalidated%3Dtrue&studio=false)

2. You create an account on Github.com

3. You connect your Github.com account to your EpicGames.com account.
* [Click here](https://www.epicgames.com/account/connected)

4. When your Github.com account is linked to your EpicGames.com account, you **must** check your email for a link to join Epic Games on github. Follow that link. 

5. After accepting the link, you should now be able to visit this page and clone or download the associated Pavlov workshop tools. 
* [Click here for the Pavlov VR Workshop tools after Joining Epic Games on Github.](https://github.com/davevill/UnrealEngine/tree/PavlovVRWorkshop)

6. You've seen and learned from the video produced by David Pascucci located here:
* [David Pascucci's great beginner video](https://youtu.be/R-dd3gqt7xQ?t=137)

### **Notes:** 

* **Upon opening a 4.21.2 Pavlov-VR project for the first time**, it will chug along at 45% for quite some time... This is normal... Let it proceed and close as many applications on your PC as you can... After this necessary first time, loading times will be much faster on future loads.

* **Upon opening a 4.21.2 Pavlov-VR project for the first time**, if you cannot find the Pavlov-VR workshop tools in your project, it is likely because you are launching the product from within the ZIP file. This is a common pitfall. Please extract the zip contents to a unique folder prior to launching the file titled Pavlov.uproject.


# Beginners must watch:

### Getting "Free assets" and "Moving them into your map" [Video](https://www.youtube.com/watch?v=QWmRi6JjTps)
Three correct methods for getting assets into your map.

* (1) "Add to project" from the Epic Games launcher... "Move" the asset from the Content folder into the UGC folder.

* (2) Open another project (project1) with assets that you wish to migrate from Project1 to Project2, right click on the assets and choose the option to "migrate them", send the migration to the "Content" folder of the recipient Project2.

* (3) Simply "import" an asset into the UGC folder.


# Working with and making Static Meshes:

### Making a static mesh asset out of Brush / BSP geometry [Video](https://www.youtube.com/watch?v=K0-d5m3dtrI)

* (1) How to use Brush BSP geometry editing to create complex shapes that match your design goals.

* (2) How to fix and align textures on a Brush BSP geometry

* (3) How to convert Brush BSP geometry to a static mesh that performs better in VR.

### Fixing a static mesh asset that renders all black after hitting build [Video](https://www.youtube.com/watch?v=gSNOBGcfU4k)

* (1) Lightmaps explained in under 4 minutes. (Simplified)

* (2) Solution demonstrated in under 4 minutes. (Simplified)

### Combine identical static meshes into one, combine material references into one, and reduce your draw calls [Video](https://www.youtube.com/watch?v=It8guk2SVa4)

* (1) Lightmaps explained in under 10 minutes. (Simplified)

* (2) Exporting a mesh from UE4 into Blender explained in under 10 minutes. (Simplified)

* (3) Combining meshes into a single mesh in UE4.

* (4) Combining material references from many to one to reduce draw calls.

# Mod videos and guides:

* Mark Dey's 1v1 Mod guide: [Video](https://youtu.be/gGtaLXjIMIw)

* Mark Dey's build your own mod guide: [Video](https://www.youtube.com/watch?v=XrzPtPZ-U0Q)



# Other videos and guides:

### Change your Pavlov-VR controller bindings from the Windows Desktop [Link](http://127.0.0.1:8998/dashboard/controllerbinding.html)

* Step 1. open SteamVR

* Step 2. be on the desktop and navigate your browser to [link](http://127.0.0.1:8998/dashboard/controllerbinding.html)


### Avoid harassment on discord with modified CSS [Video](https://www.youtube.com/watch?v=Uu6M_s-mh_Y)

* Tired of being trolled, stalked, and harassed by discord people? Have a set of moderators that simply won't ban the perpetrators because they provide some value to the community in other ways? Here is a great solution for you. This solution has helped me avoid such perfectly respectful folks who stalk and harass me. Blocking people in Discord is seemingly ineffective because Discord's interface highlights the blocked user's messages rather than hides them.

**PATCHED DISCORD:** 

https://github.com/rauenzi/BetterDiscordApp/releases/download/0.3.1/BandagedBD_Windows.exe


**CUSTOM CSS:** 

`.messageGroupBlocked-3wrQQX , .messageGroupBlockedBtn-1PBBh- `

`{`

 `display:none `

`}`


# Sources

* Over 1500 hours of personal experience learning, developing, and working to produce Pavlov VR specific content with these tools.

* http://wiki.pavlov-vr.com/index.php?title=Getting_Started