# 1. Add UdonAssetDatabase to The Scene

**Udonity Editor Descritor**'s inspector has a tip for adding **UdonAssetDatabase** into the scene, by clicking this, it will be added automatically and focused on in the editor:

![image](https://github.com/Varneon/VUdon-Udonity/assets/26690821/75392fed-3206-46e8-bea9-7e44a47f5be2)

# 2. Generate The Shader Library

If you want to be able to modify materials on the inspector window, click the button, `Generate Shader Library`.

This will store all of the known properties of the shaders in your project in order to let Udonity's material inspector know what properties to display.

![image](https://github.com/Varneon/VUdon-Udonity/assets/26690821/9e2df6eb-606a-4e75-b7bb-b678b53cfeb7)

# 3. Generate The UdonAssetDatabase

>[!CAUTION]
>Generating a clone of your Unity project's Asset Database for Udonity may cause unexpected behaviour during runtime.
>
>This is only recommended to be used in small projects where you absolutely want to validate the sources for the assets being referenced in the scene. 

If you want the project's Asset Database to be available in Udonity, press the button on the bottom of the inspector, `Generate Asset Database`

![image](https://github.com/Varneon/VUdon-Udonity/assets/26690821/bbf9e162-4b14-411f-b71d-c21d17f8fd0b)