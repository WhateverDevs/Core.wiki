You can create your own processing hooks - code that will run before or after the build to perform extra tasks.

# Setup

To enable the processing hooks, go to WhateverDevs/Build/Create Processor Hooks Library. Once the library is created, it
will be read when building and the hooks in it will run automatically.

> The library must always be located at Assets/Data/BuildProcessorHooks.asset.

# Creating a hook

To create a processing hook, create a class that inherits
from [BuildProcessorHook](https://github.com/WhateverDevs/Core/blob/master/Runtime/Build/BuildProcessorHook.cs), You
will need to implement the RunHook(string buildPath) method, which is the logic that will run either before or after
build.

The [CopyFolderToBuild](https://github.com/WhateverDevs/Core/blob/master/Runtime/Build/Hooks/CopyFolderToBuild.cs) class
included in the core is a good example of a hook. It is of course designed to run after the build:

````c#
using System.IO;
using Sirenix.OdinInspector;
using UnityEngine;
using WhateverDevs.Core.Runtime.Common;

namespace WhateverDevs.Core.Runtime.Build.Hooks
{
    /// <summary>
    /// Copy a folder to the build path after building.
    /// </summary>
    [CreateAssetMenu(menuName = "WhateverDevs/BuildHooks/CopyFolder", fileName = "CopyFolderToBuild")]
    public class CopyFolderToBuild : BuildProcessorHook
    {
        [FolderPath]
        public string Folder;

        /// <summary>
        /// Run the hook.
        /// </summary>
        /// <param name="buildPath"></param>
        /// <returns></returns>
        public override bool RunHook(string buildPath)
        {
            DirectoryInfo originalFolderInfo = new DirectoryInfo(Folder);
            DirectoryInfo buildParent = new DirectoryInfo(buildPath).Parent;
            DirectoryInfo targetFolder = new DirectoryInfo(buildParent + "/" + originalFolderInfo.Name);

            if (targetFolder.Exists) Utils.DeleteDirectory(targetFolder.FullName);

            targetFolder.Create();
            
            Logger.Info("Copying folder " + Folder + " to build.");

            Utils.CopyFilesRecursively(originalFolderInfo, targetFolder);
            return true;
        }
    }
}
````

> Keep in mind that, for now, hooks have to be created on a runtime assembly. We plan to change it in the future but for now use `#if UNITY_EDITOR` checks when running editor code inside the hooks.

Once you have created the hook class, create the scriptable object on the project and reference it on the library either
on pre build or post build hooks.

![](Images/BuildHooks/Library.png)

That's it. Whenever you build, the logic you implemented on the hook will run.