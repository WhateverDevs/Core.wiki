# Overview

This is the Core of all WhateverDevs' framework. It contains all the basic functionality that we use across all our
modules and projects.

We use Extenject and Odin (in editor only mode) as dependencies of this core. We distribute them in our own private
package manager, but you may want to change your approach on your fork.

We also use TextMesh Pro and the Extended Editor from Varguiniano, which are free/open.

Below is a summary of all the features included in this core.

## Runtime tools

* [Logging system](https://github.com/WhateverDevs/Core/wiki/Logging-System).
* [Whatever Behaviour](https://github.com/WhateverDevs/Core/wiki/WhateverBehaviour).
* [Serialization system](https://github.com/WhateverDevs/Core/wiki/Serialization).
* [Persistence system](https://github.com/WhateverDevs/Core/wiki/Persistence).
* [Configuration system](https://github.com/WhateverDevs/Core/wiki/Configuration-System).
* [Versioning system](https://github.com/WhateverDevs/Core/wiki/Versioning).
* [Properly implemented singleton pattern](https://github.com/WhateverDevs/Core/wiki/Singleton).
* [Extended data structures](https://github.com/WhateverDevs/Core/wiki/DataStructures).
* [Extended Extenject functionality](https://github.com/WhateverDevs/Core/wiki/Extenject).
* [Extended UI functionality](https://github.com/WhateverDevs/Core/wiki/Ui).
* [Rendering](https://github.com/WhateverDevs/Core/wiki/Rendering).
* [Other functionality](https://github.com/WhateverDevs/Core/wiki/Other-Functionality).

## Editor Tools

* [Build processing hooks](https://github.com/WhateverDevs/Core/wiki/Build-Proccessing-Hooks).
* [Editor cache cleaning](https://github.com/WhateverDevs/Core/wiki/Editor-Cache-Cleaning).
* [Missing script searcher](https://github.com/WhateverDevs/Core/wiki/MissingScriptSearcher).
* [Other functionality](https://github.com/WhateverDevs/Core/wiki/Other-Editor-Functionality).

# Setup

You will need basic knowledge about how Extenject works to use this Core. You can have a look at [Extenject's
documentation](https://github.com/modesttree/Zenject).

Also, Infallible Code has a really good beginners tutorial: https://www.youtube.com/watch?v=6tn8pMQuxEk

Let's start with setting up from an empty project. You can create it on any Unity version you want, but we are right now
pushing functionality to 2022.3 and up.

## Downloading the package

> This part will work for you if you have access to the WhateverDev's package registry and [have set it up on your computer](https://github.com/WhateverDevs/Core/wiki/Logging-in-Unity-to-the-Package-server). If not, you will have to figure it out yourself.

Once you have created the project, open the package manager and click the gear button to open settings.

![](Images/Setup/OpenUPMSettings.png)

Click on advanced project settings and add a new registry. Set the data the following data and hit save. Also enable pre
release packages and show dependencies.

```
Name: Whatever Devs
URL: http://upm.rodrigovarga.com
Scopes: whateverdevs, varguiniano
```

![](Images/Setup/UPMSettings.png)

If you return to the package manager and hit the refresh button on the bottom, you will be able to see a new scope to
get packages from on the top, under "My Registries".

![](Images/Setup/MyRegistries.png)

> Sometimes Unity doesn't get this right away, if you are not seeing the "My Registries" option, try closing Unity, deleting the Library folder from the project and opening Unity again. If it still doesn't show up, don't worry, keep going.

>Before installing the core package, uninstall Unity's Version Control package, which comes installed by default. There
is currently a bug with a Plastic dll that makes both plugins incompatible, but it shouldn't affect you in any way.

Now it's time to install the Core package. You can select it on the list under "My Registries".

> If you don't see the "My Registries" option, open the manifest.json file under the Packages folder, add the following line to the dependencies and go back to Unity.
> ````json
> "whateverdevs.core": "0.2.19",
>````

## Setting basic configurations

After the package finishes installing, hit play, you will be prompted to create a configuration asset for the logger.
Click "Sure" to create it. You will notice that a link.xml file has also been created on the assets folder.

After this, you have finished installing the basic core functionality, which just includes logging. Other features might
require additional setup that you will find explained on their respective pages.

## Assembly setups

We recommend using assemblies for every piece of code you write. In most cases you reference the Core in one of your
assemblies, you will want to override the dll references and reference the Log4Net, Zenject and Odin Attributes dlls.

![](Images/Setup/Assemblies.png)

## Recommendations

We recommend to also install
the [Default Toolbar Buttons package](https://github.com/WhateverDevs/DefaultToolbarButtons) to help you with navigating
through the editor. While this is not necessary to use the core, other pages on this wiki might have tutorials using
this buttons.