# Overview

This is one of the key systems of our core. It allows you to load and save configurations and inject them across the
project to be used where needed.

The main part of the system is
the [IConfigurationManager](https://github.com/WhateverDevs/Core/blob/master/Runtime/Configuration/IConfigurationManager.cs)
. Other classes can use it for both loading and saving configuration, as well as subscribing to updates to
configuration.

While you can implement your own Configuration Manager, we already
have [one](https://github.com/WhateverDevs/Core/blob/master/Runtime/Configuration/ConfigurationManager.cs) that should
work for almost every use case.

# Using the configuration system

## Creating a configuration

First of all, you will need a configuration that you want to save or load. Configurations consist of two classes. One
inherits
from [ConfigurationData](https://github.com/WhateverDevs/Core/blob/master/Runtime/Configuration/ConfigurationData.cs)
and stores the actual data the configuration has. The second one must
implement [IConfiguration](https://github.com/WhateverDevs/Core/blob/master/Runtime/Configuration/IConfiguration.cs) and
is the one that Unity can use a holder of the data class. This can be anything you want and implement different logics,
but we already have some implementations ready for you.

IConfiguration implementations have two tasks to achieve. The first one is being able to be read by Unity. For that we
implement the [ConfigurationScriptableHolder]() class, that allows us to have an IConfiguration as a Scriptable Object.
The second task is to decide, from the list of persisters that can be injected into it, which criteria to follow when
choosing to load or save from different persisters. For that, we implemented
the [ConfigurationScriptableHolderUsingFirstValidPersister](https://github.com/WhateverDevs/Core/blob/master/Runtime/Configuration/ConfigurationScriptableHolderUsingFirstValidPersister.cs)
class. Its long name tells us exactly what it does. It's an scriptable object that, when saving a configuration, it will
save it to all available persisters. When loading it, it will take the configuration from the first persister that
returns a valid one.

You can of course implement your own IConfiguration classes but the easiest configuration implementation would be using
the ones that we have just presented like so:

````c#
using System;
using UnityEngine;
using WhateverDevs.Core.Runtime.Configuration;

namespace WhateverDevs.CoreTutorial.Runtime.Configuration
{
    [CreateAssetMenu(menuName = "WhateverDevs/Test/TestConfiguration", fileName = "TestConfiguration")]
    public class TestConfiguration : ConfigurationScriptableHolderUsingFirstValidPersister<TestConfigurationData>
    {
    }

    [Serializable]
    public class TestConfigurationData : ConfigurationData
    {
        public string SomeString;

        public int SomeInt;

        // Necessary since version 0.3.0.
        protected override TConfigurationData Clone<TConfigurationData>() =>
            new TestConfigurationData
            {
                SomeString = SomeString,
                SomeInt = SomeInt
            } as TConfigurationData;
    }
}
````

We can now create the scriptable object on our assets folder. The scriptable object will have a field for the
configuration, this can be used by persisters as a file name or an entry on a database, for example. In this case, we
will name it "Test.cfg". We will also fill some dummy data on the config data that is currently loaded.

![](Images/Configuration/CreatingConfig.png)

### Default values

> Available since 0.3.0.

Configurations now have default values that will be used when run in devices that don't have a previous config file.

## Saving and loading the configuration

Now we need some persisters so that our configuration can be saved and loaded. The configuration system already comes
with two specific configuration persisters that we can use.
The [ConfigurationJsonFilePersisterOnLocalFolder](https://github.com/WhateverDevs/Core/blob/master/Runtime/Configuration/ConfigurationJsonFilePersisterOnLocalFolder.cs)
will allow us to persist the configuration as a json into a folder next to the executable and
the [ConfigurationJsonFilePersisterOnPersistentDataPath](https://github.com/WhateverDevs/Core/blob/master/Runtime/Configuration/ConfigurationJsonFilePersisterOnPersistentDataPath.cs)
will allow us to persist it as a json on the app's persistent data path.

The reasons behind using these two is configurations we want to update vs configurations we want the user to customize
and not get overriden by updates. We usually inject the local folder persister to all configurations, that way they
always have a default that gets overriden when we push an app update. For the configurations that we don't won't to be
overriden, like for example the language the app is displayed in, we also inject the persistent data path persister.
That way, if the user has saved a configuration and therefore overriden it, it will save on the persistent data path.
The next time it is loaded, it will loaded from there as we inject it first. If it doesn't exist on the data path
because it hasn't been overriden, it will load it from the default one on the local folder.

Let's see how to apply this to a real example, we will use both persisters for this example.

### Saving and loading on editor

As we already mentioned on the [Persistence](https://github.com/WhateverDevs/Core/wiki/Persistence) section, we need to
have scriptable objects of the persisters to be able to reference them on editor. You can create the persister
scriptables with Create/WhateverDevs/Persistence/ConfigurationJsonFileOnLocal and
Create/WhateverDevs/Persistence/ConfigurationJsonFilePersistentDataPath respectively. They will both need a reference to
a [json serializer scriptable](https://github.com/WhateverDevs/Core/wiki/Serialization#using-the-json-serializer).

Once you have created them go back to your configuration scriptable and click on the arrow on the right of the "Save"
button. These are the parameters for the Save method. Odin will prompt you to create a PersisterScriptable array as
parameter and then you will be able to add persisters to the array. Let's add both persisters. First the data path and
then the local folder.

![](Images/Configuration/SaveParameters.png)

> Note that these parameters don't save when you close the inspector since they are just that, parameters that you pass to a method. It is not data that is saved into the configuration since the persisters that it will use on runtime are injected.

After you click save, two files will have been created on your system. One would be on a folder called Configuration on
your project root. The other will be on the app's persistent data path. To prove the concept, let's change the file in
the persistent data path to have different data, but leave the one on the local folder untouched.

![](Images/Configuration/DataPathConfig.png)
![](Images/Configuration/LocalConfig.png)

Now let's pass the same persisters on the same order to the load method.

![](Images/Configuration/LoadParameters.png)

When you hit load, you'll notice the data has changed. It has found a valid configuration with the first persister and
has loaded that one.

![](Images/Configuration/FirstLoad.png)

Now delete the file in the data path and hit load again. Now it has failed to load it with the first persister and has
defaulted to the second one.

![](Images/Configuration/SecondLoad.png)

Let's now implement this to work automagically on runtime.

### Saving and loading on runtime

To be able to let the configuration manager know about the configurations and inject the persisters into each of them,
you will need an installer. We find it is easier to have all of this on the same installer, but you may disagree.

We already have
the [ConfigurationManagerInstaller](https://github.com/WhateverDevs/Core/blob/master/Runtime/Configuration/ConfigurationManagerInstaller.cs)
ready with some basic functionality. This installer queues the configurations for injection and injects them all into
the configuration manager. The only thing we need to define is which configuration gets which persisters. Following the
philosophy we defined before, this is an example of an installer that is used on one
of [Varguiniano's games](https://rodrigovarga.com/):

````c#
using UnityEngine;
using Varguiniano.HeberGoesBackOnAnAdventure.Runtime.Common.Initialization;
using WhateverDevs.Core.Runtime.Configuration;
using WhateverDevs.Core.Runtime.Persistence;
using WhateverDevs.Localization.Runtime;

namespace Varguiniano.HeberGoesBackOnAnAdventure.Runtime.Configuration
{
    /// <summary>
    /// Extenject installer for the Configuration Manager.
    /// We inject different persisters depending on if we want the user to have a local persistent copy of the config.
    /// </summary>
    [CreateAssetMenu(menuName = "Varguiniano/HGBOAA/DI/ConfigurationManager", fileName = "ConfigurationManagerInstaller")]
    public class ConfigurationManagerInstaller : WhateverDevs.Core.Runtime.Configuration.ConfigurationManagerInstaller
    {
        /// <summary>
        /// Set the persisters for each of the configs, then call the base injection.
        /// </summary>
        public override void InstallBindings()
        {
            // Add the persister to persistent data first to the configurations we want so
            // they will first try to load the persistent data path copy and then the local copy.
            Container.Bind<IPersister>()
                     .To<ConfigurationJsonFilePersisterOnPersistentDataPath>()
                     .AsCached()
                     .WhenInjectedInto<LocalizerConfiguration>()
                     .Lazy();
            
            Container.Bind<IPersister>()
                     .To<ConfigurationJsonFilePersisterOnPersistentDataPath>()
                     .AsCached()
                     .WhenInjectedInto<FirstTimeSetupConfigFile>()
                     .Lazy();

            // All configurations should use the local folder as it is our way to distribute configs.
            Container.Bind<IPersister>()
                     .To<ConfigurationJsonFilePersisterOnLocalFolder>()
                     .AsCached()
                     .WhenInjectedInto<IConfiguration>()
                     .Lazy();

            base.InstallBindings();
        }
    }
}
````

As you can see, we first inject the data path persister in the configurations that we want to have a user override, then
we inject the local folder on all of them. Finally, we call the installer on the base class to finish the setup.

This is how the installer looks like on its inspector:

![](Images/Configuration/ConfigurationManagerInstaller.png)

As you can see, it only needs a reference to each of the configurations on the app, it will take care of the rest.

Coming back to our example, let's create an installer with the same idea:

````c#
using UnityEngine;
using WhateverDevs.Core.Runtime.Configuration;
using WhateverDevs.Core.Runtime.Persistence;

namespace WhateverDevs.CoreTutorial.Runtime.Configuration
{
    [CreateAssetMenu(menuName = "WhateverDevs/Test/DI/Configuration/ConfigurationManagerInstaller",
                     fileName = "ConfigurationManagerInstaller")]
    public class ConfigurationInstaller : ConfigurationManagerInstaller
    {
        public override void InstallBindings()
        {
            // Add the persister to persistent data first to the configurations we want so
            // they will first try to load the persistent data path copy and then the local copy.
            Container.Bind<IPersister>()
                     .To<ConfigurationJsonFilePersisterOnPersistentDataPath>()
                     .AsCached()
                     .WhenInjectedInto<TestConfiguration>()
                     .Lazy();

            // All configurations should use the local folder as it is our way to distribute configs.
            Container.Bind<IPersister>()
                     .To<ConfigurationJsonFilePersisterOnLocalFolder>()
                     .AsCached()
                     .WhenInjectedInto<IConfiguration>()
                     .Lazy();

            base.InstallBindings();
        }
    }
}
````

Then create the asset and reference our configuration on the list.

![](Images/Configuration/ConfigurationManagerInstallerExample.png)

Now add it to the project context and you are ready to hit play.

> For obvious reasons, these persisters need a json persister installer that feeds them a json serializer, so add it as well. You can create the installer with Create/WhateverDevs/DI/Persistence/JsonPersisterInstaller.

![](Images/Configuration/ProjectContext.png)

After clicking play, open the inspector of your configuration asset. You'll see the buttons have now changed.

![](Images/Configuration/InjectedPersisters.png)

You can now test saving and loading from the files using the injected persisters like we did on editor before, it should
render the same results.

#### Using the configuration from script

Now that we have our installers setup, we can finally get to the useful part, that is loading and saving the
configuration from script.

To do that, you just need to inject an IConfigurationManager reference in your scripts and use the GetConfiguration()
and SetConfiguration() methods. A simple script to test the functionality could look like this:

````c#
using WhateverDevs.Core.Runtime.Common;
using WhateverDevs.Core.Runtime.Configuration;
using WhateverDevs.CoreTutorial.Runtime.Configuration;
using Zenject;

namespace WhateverDevs.CoreTutorial.Runtime
{
    public class ConfigTest : LoggableMonoBehaviour<ConfigTest>
    {
        [Inject]
        private IConfigurationManager configurationManager;

        private void OnEnable()
        {
            if (!configurationManager.GetConfiguration(out TestConfigurationData configuration))
            {
                Logger.Error("Error when retrieving the configuration!");
                return;
            }

            Logger.Info(configuration.SomeString);

            configuration.SomeString = "New value";

            if (!configurationManager.SetConfiguration(configuration))
            {
                Logger.Error("Error setting the configuration!");
                return;
            }

            if (!configurationManager.GetConfiguration(out configuration))
            {
                Logger.Error("Error when retrieving the configuration!");
                return;
            }

            Logger.Info(configuration.SomeString);
        }
    }
}
````

> You can also subscribe to the ConfigurationUpdated event on the configuration manager to receive an event whenever a configuration gets updated.