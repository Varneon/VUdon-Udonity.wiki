> <h3>:information_source: By default, Udonity doesn't display any of the objects from your scene in its hierarchy due to performance reasons.</h3>

In order to inspect objects in your scene using Udonity, you have 3 options:

<details><summary>

### Add Transforms to Udonity Editor's Roots Array</summary>

If the objects in your world are available prior to build, you may add them directly to the Udonity Editor Descriptor's hierarchy roots array:

![image](https://github.com/Varneon/VUdon-Udonity/assets/26690821/984cc98c-7d63-4cf6-b693-abeff947f724)

</details><details><summary>

### Add UdonityRootInclusionDescriptor Component to The GameObject</summary>

If the object isn't available prior to build, you may add the `UdonityRootInclusionDescriptor` component to it, which tells Udonity to append that object to the Udonity's hierarchy on build:

![image](https://github.com/Varneon/VUdon-Udonity/assets/26690821/41d713e3-6c8f-42d2-baa6-39785d60cfd2)

</details><details><summary>

### Search The GameObjects in Udonity</summary>

If you don't want to permanently inspect the object in Udonity or you forgot to include it, you can still search any object in your world by its name.

**NOTE:** The search feature is still experimental!

* All search results treat the found object as the root of the hierarchy for appending it into the hierarchy window.
* Searching for objects that already exist in the hierarchy may result in undocumented behaviour.

</details>