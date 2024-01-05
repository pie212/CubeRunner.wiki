In this mini tutorial I will show how we made a buy screen.

We will be using arch paradise as a example here.

1. Grab our level
![image](https://github.com/pie212/CubeRunner/assets/56770035/e6d8b64e-a741-48ff-ac09-d247871aee56)
perfect

2. Copy and paste an already made buy screen, here we will take the one from the Basic levels. I highlighted it:
![image](https://github.com/pie212/CubeRunner/assets/56770035/31327863-0f21-4765-aa54-f89f237cdc59)
2a. Make sure to parent the level select to the buy parts:
![image](https://github.com/pie212/CubeRunner/assets/56770035/2e41e9b5-4d88-434a-b644-cfdc27b029f6)

3. Copy it and move it to where you need it, this will be on top of the level like so
![image](https://github.com/pie212/CubeRunner/assets/56770035/b0377316-3103-43a7-b087-4d1752bacb1f)
4. Customize to your liking!
![image](https://github.com/pie212/CubeRunner/assets/56770035/ca37ce95-8262-48f4-b188-64f2c1084963)
5. Change the connected YES and NO buttons to light up when selecting the invisible UI button
![image](https://github.com/pie212/CubeRunner/assets/56770035/29cb092f-e23c-4df7-8a11-375a78ce0799)
![image](https://github.com/pie212/CubeRunner/assets/56770035/2e166a70-bea1-4322-9c3a-136bbd639f2f)
6. Change the connected Money button and the button to show the cost
![image](https://github.com/pie212/CubeRunner/assets/56770035/47019813-8192-46e8-97b5-15fe07426a7d)
![image](https://github.com/pie212/CubeRunner/assets/56770035/076aeec2-7950-4653-867d-967b09f39446)
Creating the animations
1. Find the X where the camera resides.
![image](https://github.com/pie212/CubeRunner/assets/56770035/1d2a527e-74fb-4be5-b00f-d93707ebe7c9)

2. Create ( Name it To(levelsname)Buy, so for this example ToArchesBuy) and Copy the animations, but change the X to whatever was here, so 166.36 in this case.
so first copy and paste the original ones
![image](https://github.com/pie212/CubeRunner/assets/56770035/f0862332-033c-4d82-9976-a7ebb9acb0b8)

3. Grab the begin animation from an animation that goes to our shop area, for our example we grab the animation coordinates
 of when the animation goes to our shop. Replace the X1 coordinates with these new ones, so that means the first coordinates in the animation.
![image](https://github.com/pie212/CubeRunner/assets/56770035/91f83de9-2414-48ef-95f0-e5e77fe2b769)
Should look like this
![image](https://github.com/pie212/CubeRunner/assets/56770035/5a9b405d-9b21-4055-93ad-840c7ef91d0c)

4. Replace the last Z coordinate with your Z starting coordinate, in our case this is 18.6
![image](https://github.com/pie212/CubeRunner/assets/56770035/b0ffb7f9-5422-4488-a006-3dcd1a00bc8e)
5. Create an animation From(levelsname)Buy  --> so for this example FromArchesBuy
IN THE ANIMATOR
1. Connect all the animations to the current state, so for now we only have from basic so we add that there, if a third level set shows up we will also have to add it again, I will add an image once it happens.
![image](https://github.com/pie212/CubeRunner/assets/56770035/0504bf52-b1ea-49b6-a087-8503aae1b017)
2. Add parameters
![image](https://github.com/pie212/CubeRunner/assets/56770035/51f97881-4535-4b74-8a8b-6cea8e3a4bf0)
![image](https://github.com/pie212/CubeRunner/assets/56770035/5ee0164b-e025-495a-86ec-cc2ce0a31d36)
3. Make the animation start at the end so we do not have the ToArchFromBasic happen again
![image](https://github.com/pie212/CubeRunner/assets/56770035/f45855bf-fbed-4efb-b75a-05020cd891eb)


Voila that's it!
