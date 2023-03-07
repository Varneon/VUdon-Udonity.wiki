# Build Troubleshooting

## Prefab component layout mismatch

`Packages/com.vrchat.udonsharp/Editor/UdonSharpEditorManager`:

1) Add ` && false` in the __if__ statement on line 88:

![image](https://user-images.githubusercontent.com/26690821/222977017-cdc1c669-fa86-4c20-bf0a-1d5d2f48fa73.png)