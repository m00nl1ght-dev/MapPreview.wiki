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

There is also a DefModExtension for terrains, allowing mod developers to override the color the terrain will have in previews.
It can be used like this:

```
<modExtensions>
    <li Class="MapPreview.TerrainProperties">
        <colorInPreview>(0.5,0.6,0.7)</colorInPreview>
    </li>
</modExtensions>
```
