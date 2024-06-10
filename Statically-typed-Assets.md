The library can also generate an `Assets` object. That lists out every file in the projects resources directory. Allowing statically typed access to asset files

E.g. replace this:

`IconComponent iconComponent = new IconComponent("Textures/portraits/commsOfficer.png");`

With:

`IconComponent iconComponent = new IconComponent(Assets.Textures.Portraits.COMMS_OFFICER);`

This is also produced by the gradle plugin

```
plugins {
    id 'java'
    id 'com.onemillionworlds.typed-materials' version '1.2.1'
}

typedMaterials {
    ....
    assetConstants('your.package.assets.Assets')
}
```