It is possible to create a single assets constant that includes assets from several other modules in your project or external libraries. It does however include a slightly more complex set up

# Local modules

In each of your local gradle modules that is supplying assets (to be consumed in an assets constant in another module) include the following in your build.gradle

    plugins {
      id('java')
      id('com.onemillionworlds.typed-materials')
    };
    repositories {
        mavenCentral()
    }
    typedMaterials{
      assetsFile()
    }

This will scan the resources folder as normal but it will instead generate a file listing all the assets in the built jar. This file will be called `com_onemillionworlds_typedmaterials_assets.txt`. 

# External dependencies

For each external dependency you want to scan for assets create a gradle module and include the following in the build.gradle file

    plugins {
      id('java')
      id('com.onemillionworlds.typed-materials')
    };
    repositories {
        mavenCentral()
    }
    dependencies {
         implementation 'org.jmonkeyengine:jme3-core:3.6.1-stable'
    }
    typedMaterials{
      jarAssetsFile(".*jme3-core.*", ".*/Textures/.*")
    }

Note that the jarAssetsFile includes regexes to select the library and to select which folders within the library should be included in the `com_onemillionworlds_typedmaterials_assets.txt` file

# Producing a single assets constant

Create one gradle module that depends on all your other assets module (both local and library). For each one extract the `com_onemillionworlds_typedmaterials_assets.txt` file and create a AssetConstants task that takes each of these files as an input

    import com.onemillionworlds.tasks.AssetConstants
    
    plugins {
      id('java')
      id('com.onemillionworlds.typed-materials')
    };
    repositories {
        mavenCentral()
    }
    dependencies {
        implementation project(':assetsJme')
        implementation project(':assetsLocal')
    }
    
    tasks.register('copyTypedLocalMaterialsFile', Copy) {
        def sourceModule = project(':assetsLocal')
        def sourceFilePath = 'build/resources/main/com_onemillionworlds_typedmaterials_assets.txt'
    
        dependsOn sourceModule.tasks.named('processResources')
        from sourceModule.file(sourceFilePath) // Reference the file within the source module
        into "${layout.buildDirectory.get()}/typedMaterials/localMaterials" // Destination folder in build directory
    }
    
    tasks.named('processResources') {
        dependsOn 'copyTypedLocalMaterialsFile'
    }
    
    tasks.register('copyTypedJarMaterialsFile', Copy) {
        def sourceModule = project(':assetsJme')
        def sourceFilePath = 'build/resources/main/com_onemillionworlds_typedmaterials_assets.txt'
    
        dependsOn sourceModule.tasks.named('processResources')
        from sourceModule.file(sourceFilePath) // Reference the file within the source module
        into "${layout.buildDirectory.get()}/typedMaterials/jmeMaterials" // Destination folder in build directory
    }
    
    tasks.register('generateAssetsConstant', AssetConstants) {
        dependsOn 'copyTypedJarMaterialsFile'
        dependsOn 'copyTypedLocalMaterialsFile'
        assetFlatFiles = files(
        "${layout.buildDirectory.get()}/typedMaterials/jmeMaterials/com_onemillionworlds_typedmaterials_assets.txt",
        "${layout.buildDirectory.get()}/typedMaterials/localMaterials/com_onemillionworlds_typedmaterials_assets.txt")
        fullyQualifiedAssetsClass = 'com.myproject.assets.Assets'
        outputSourcesRoot = file("${projectDir}/src/main/generated/java")
    }
    
    tasks.named('compileJava') {
        dependsOn 'generateAssetsConstant'
    }
    
    sourceSets.main.java.srcDirs += 'src/main/generated/java'
    
This will create a single Assets.java file containing constants for all the assets. The assets will also have a comment indicating which library/module they originated from