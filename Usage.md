### Generating the Mod
1. Input a name for your mod in the `Mod Name` field.
1. Fill in your username in the `Author Name` field for in-game credit.
1. Use the `Choose File` button to select a texture file. Optimal textures are square, at least 1024x1024px, and preferably tileable.
   - Find and download free-to-use textures from my [Camouflage Blueprint Maker](https://bijx.github.io/Camouflage-Blueprint-Generator/) project!
1. Choose the addons to include in your mod. The `Base Uniform` is always included; additional equipment options are available.
1. Optional: The `Blend Uniform with Normal` feature combines your texture with the base normal map for added detail such as pocket outlines and fabric wrinkles. Experiment to see which setting suits your needs.
1. Click "Create Mod" and wait for the confirmation message. Processing time varies based on the number of selected addons. Encounter any issues? Report them [here](https://github.com/bijx/ARMA-3-Camo-Mod-Maker/issues).

### Packaging the Mod

Follow these steps to package your mod:

1. **Locate the Created Mod:**
   - After creation, your mod will be a ZIP file in the `\CamoModMaker-win32-x64\resources\app\` directory.
     ![Zip File Location](https://imgur.com/jAKjbes.png)

2. **Prepare the Mod Folders:**
   - Move the ZIP file to an empty folder on your machine and extract it. You will get two folders named after your class, one of which is prefixed with an `@` symbol.
     ![Two Generated Mod Folders](https://imgur.com/mWDqHku.png)

3. **Set Up the Addon Builder:**
   - Open **Arma 3 Tools** and start the **Addon Builder**.
   - In `Addon Source Directory`, enter the path to the folder without the `@` symbol.
   - In `Destination Directory or Filename`, enter the path to the `Addons` folder inside the folder with the `@` symbol.
     - Example: If your mod is named `EpicUSMod`, set up the Addon Builder as shown:
       ![Addons Folder](https://imgur.com/0BgDWDF.png)

4. **Build the Mod:**
   - Click the `Pack` button in the Addon Builder and wait for the confirmation of a successful build.
     ![Build Success](https://imgur.com/7G3QUIy.png)

5. **Load the Mod in Arma 3:**
   - Drag the entire folder with the `@` prefix into the Arma 3 Launcher mod menu to load your mod.
     ![Drag mod folder into launcher](https://imgur.com/E7Syx0J.png)


## Example Result:
![](https://imgur.com/G2d2oFp.png)