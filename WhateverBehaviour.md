> Available since 0.4.2.

This is our custom implementation of Monobehaviour, providing some aditional functionality. To use it, just inherit from it:

````c#
using WhateverDevs.Core.Runtime.Behaviours;

namespace WhateverDevs.CoreTutorial.Runtime
{
    public class YourCoolComponent : WhateverBehaviour<LoggerTest>
    {
        
    }
}
````

This component will have all the [Logging](https://github.com/WhateverDevs/Core/wiki/Logging-System) functionality, plus some aditional stuff:

# Cached components

Use the GetCachedComponent<T>() methods instead of GetComponent<T>() methods to have the component reference cached. This way GetComponent will only be called the first time you access the reference. This cache is shared among all WhateverBehaviours in the gameobject so it doesn't take that much space.

# Other cached properties

The behaviour also has a [WaitForEndOfFrame](https://docs.unity3d.com/ScriptReference/WaitForEndOfFrame.html) object cached so it can be repeatedly used in Coroutines.