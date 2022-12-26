# CameraEditor
* Unity Editor's `CameraEditor`'s `Target Eye` field doesn't automatically refresh if the `Camera.stereoTargetEye` property is being set via script. _(Field gets properly refreshed on Udonity when modifying via Unity Editor's inspector)_

# Prohibited Unity Events
> Due to the UI events targeting following types are forbidden, major workarounds have to be put in place in order to develop the optimal user experience:
* `TMP_Dropdown` (`set_value`, `SetValueWithoutNotify`)