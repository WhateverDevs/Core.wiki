The first time you build the app, you will be prompted to create a version asset if you haven't already.

![](Images/Versioning/CreatePrompt.png)

> Alternatively, you can create it manually with WhateverDevs/Version, the version asset should always be located on Assets/Data/Version.asset.

On the version asset you can store information about the app version, along with the date it was build and the stability
of it.

![](Images/Versioning/Example.png)

When building, you will be prompted for updating the minor version number so you can easily differentiate the builds.

![](Images/Versioning/ShiftVersionPrompt.png)

This version asset can be used on your project for version checking as you want. The easiest way is to add a
[VersionInstaller](https://github.com/WhateverDevs/Core/blob/master/Runtime/Build/VersionInstaller.cs) to your project
context. You can create the installer with Create/WhateverDevs/DI/Version. It just needs a reference to the version.
Then you can use the version on your scripts by injecting it.

````c#
[Inject]
public Version Version;
````

A simple example of using the version is displaying it on screen. You can attach
the [DisplayVersionOnText](https://github.com/WhateverDevs/Core/blob/master/Runtime/Ui/DisplayVersionOnText.cs)
behaviour to a text mesh pro text for it to display the version on runtime.

> This version asset is vastly used by our [Addressable and Scene Management package](https://github.com/WhateverDevs/SceneManagement).