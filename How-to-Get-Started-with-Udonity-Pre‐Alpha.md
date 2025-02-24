# 1. Import Everything from TextMeshPro!

> [!CAUTION]
> <i>Not importing TextMeshPro Essentials, Examples and Extras before importing Udonity may cause Udonity to become permanently corrupted for builds.</i>

> [!WARNING]
> In order for Udonity to function properly, you have to import both the [_**TextMeshPro Essential Resources**_](https://docs.unity3d.com/Packages/com.unity.textmeshpro@3.0/manual/index.html#installation) **AND** [_**TextMeshPro Examples and Extras**_](https://docs.unity3d.com/Packages/com.unity.textmeshpro@3.0/manual/index.html#installation) from TextMeshPro.

You can import both packages from your toolbar:
* `Window`
  * `TextMeshPro`
    * `Import TextMeshPro Essential Resources`
    * `Import TextMeshPro Examples and Extras`

![image](https://github.com/Varneon/VUdon-Udonity/assets/26690821/319ce909-ba40-477f-b0f1-0dd5151fa69f)

***

# 2. Add Repository Listings to Your VRChat Creator Companion

>[!IMPORTANT]
>Importing Udonity via VCC is highly recommended due to the large number of package dependencies!

Head over to https://vpm.varneon.com/ and add both the `VUdon` and `VUdon - Experimental` listings to your VCC

![image](https://github.com/user-attachments/assets/c842f607-be24-4563-8544-b70af7e51539)

> [!NOTE]
> Alternatively, you can also add the repository listings manually:
> <pre lang="md">https://vpm.varneon.com/vudon</pre>
> <pre lang="md">https://vpm.varneon.com/vudon-experimental</pre>

***

# 3. Import Udonity into Your Unity Project

After everything from TextMeshPro has been imported and listings have been added to your VRChat Creator Companion, you may proceed to importing Udonity into your project.

Make sure the `Selected Repos` dropdown contains the `Varneon - VUdon - Experimental` listing in order to see the Udonity package.
![image](https://github.com/user-attachments/assets/7b750c5d-bc51-4e3a-a877-a548587ce5ef)

Press the `+` button on the right side to add Udonity and all of its dependencies into your project.
![image](https://github.com/user-attachments/assets/f94cd9f2-cf58-4cad-8845-8af845d38f8f)

***

# 4. Complete The Udonity Post-Import Steps

> [!IMPORTANT]
> In order for Udonity to function as intended, you have to set the sprite packing mode of the project to the correct setting and import editor icons.

Click the orange buttons below to complete the steps:

![jsZtdc71gb](https://github.com/Varneon/VUdon-Udonity/assets/26690821/92d25f8d-bdbe-4c98-a5b3-57be7a324dc0)

***

# 5. Add Udonity to Scene

> [!NOTE]
> After all steps above have been completed, Udonity's welcome screen should show a button for adding Udonity into the current scene.

![image](https://github.com/Varneon/VUdon-Udonity/assets/26690821/3046db58-62fb-4488-891f-857342cd25b5)

![image](https://github.com/Varneon/VUdon-Udonity/assets/26690821/2ecf391b-5d9b-4cf8-b32c-9c36a5197a4b)

>[!TIP]
>You should now have the Udonity Editor in your scene and it should be functional as soon as you enter the playmode using ClientSim or build the world.

***

## Follow the further instructions on these pages to finalize the setup of Udonity

> [How to Add Objects to Udonity's Hierarchy for Inspection](https://github.com/Varneon/VUdon-Udonity/wiki/How-to-Add-Objects-to-Udonity's-Hierarchy-for-Inspection)

> [How to Make Your Unity Project's Asset Database Available in Udonity](https://github.com/Varneon/VUdon-Udonity/wiki/How-to-Make-Your-Unity-Project's-Asset-Database-Available-in-Udonity)