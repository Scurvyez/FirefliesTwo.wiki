For anyone wishing to add custom biomes to the list of allowed biomes for firefly spawning (soil terrain permitting), use the following approach to target the proper list and add the desired BiomeDef(s) by `defName`. The `AB_TarPits` biome from Alpha Biomes is used as an example below.

```xml
<Operation Class="PatchOperationFindMod">
    <mods>
        <li>FirefliesTwo</li>
    </mods>
    <match Class="PatchOperationAdd">
        <xpath>/Defs/FirefliesTwoO.FFConfigDef[defName = "FF_Config"]/allowedBiomes</xpath>
        <value>
            <li>AB_TarPits</li>
        </value>
    </match>
</Operation>
```