# XML Extensions for mod developers

Map Preview adds a DefModExtension for GenSteps which mod developers can use to configure whether the GenStep should be included in map previews.
It can be used like this:

```
<modExtensions>
    <li Class="MapPreview.GenStepProperties">
        <includeInPreviews>true</includeInPreviews>
    </li>
</modExtensions>
```
