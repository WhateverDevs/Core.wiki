Our Core uses a logging system based on [Log4Net](https://logging.apache.org/log4net/) that works on top of the Unity
one to provide more functionality.

* Adds [Console Pro](https://assetstore.unity.com/packages/tools/utilities/editor-console-pro-11889) 's format to the log
  so it can be easily read by it.
* Dumps the logs to a log file.
* Opens a network socket to be able to connect an external terminal.
* Provides an Error event for runtime info.

# Using the logger

To use the logger, you just need to inherit from a Loggable class and provide the inheriting class as a generic. Then
you can access the Logger object. If you are on a static method, you can access the StaticLogger object.

````c#
using WhateverDevs.Core.Runtime.Common;

namespace WhateverDevs.CoreTutorial.Runtime
{
    public class LoggerTest : LoggableMonoBehaviour<LoggerTest>
    {
        private void OnEnable()
        {
            Logger.Info("Test");
            StaticTest();
        }

        private static void StaticTest()
        {
            StaticLogger.Warn("Test");
        }
    }
}
````

There are multiple loggable classes included in the Core.

* [Loggable](https://github.com/WhateverDevs/Core/blob/master/Runtime/Common/Loggable.cs) - Pure .NET.
* [LoggableMonoBehaviour](https://github.com/WhateverDevs/Core/blob/master/Runtime/Common/LoggableMonoBehaviour.cs).
* [LoggableScriptableObject](https://github.com/WhateverDevs/Core/blob/master/Runtime/Common/LoggableScriptableObject.cs).
* [LoggableStateMachineBehaviour](https://github.com/WhateverDevs/Core/blob/master/Runtime/Common/LoggableStateMachineBehaviour.cs).
* [LoggableEditorWindow](https://github.com/WhateverDevs/Core/blob/master/Editor/Common/LoggableEditorWindow.cs) - Only on editor assemblies.

If you need a different loggable class, you can do so by implementing the [ILoggable](https://github.com/WhateverDevs/Core/blob/master/Runtime/Common/ILoggable.cs) interface and copying the code from
the [Loggable](https://github.com/WhateverDevs/Core/blob/master/Runtime/Common/Loggable.cs) class.

# Console Pro

The previous code will show like this in Console Pro:

![](Images/Logging/ConsolePro.png)

All logs passed through the logging system will have:

* The reference to the class that logged them (namespace + class). You can filter in Console Pro to only see logs from
  specific classes.
* The time when it was logged.
* The type of log.
* The line that logged it. This also works on build if you build with script debugging enabled.
* The actual log text.

# Log file

The log dump file can be found at the app's persistent data path, under the logs folder. There will be a log file for
each app run.

# External terminal

We are developing a [terminal](https://github.com/WhateverDevs/Terminal) to connect to the logger at any time but it is
on its early stages of development and it's ugly as hell.

# Error event

The [AppEventsListener](https://github.com/WhateverDevs/Core/blob/master/Runtime/Common/AppEventsListener.cs) singleton has an event that is raised every time an error or exception is logged, allowing you to
connect to it and show error screens to the users.

````c#
AppEventsListener.Instance.ErrorLogged += ShowError;
````